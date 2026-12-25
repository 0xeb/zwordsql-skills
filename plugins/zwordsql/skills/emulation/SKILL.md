---
name: emulation
description: Run a function in Zword's emulator from SQL with the emulation table - pass arguments and buffers, stub imports, stop at an instruction and read registers, read return values and written memory, and emulate many functions in one query.
---

# zwordsql: Emulating Functions (`emulation`)

`emulation(func_addr, options, section, name, value, addr)` runs **one function** in Zword's
emulator and returns the run as rows, one per fact. Zword executes its own lifted model of the
code, never the host CPU, so a run is safe on any binary. The model can be wrong where the lifter
is; an instruction it does not model stops the run (`unmodeled_instruction`) rather than being
guessed. The emulator runs x86-64 (ELF, PE, Mach-O) and AArch64 (ELF, Mach-O, PE) code; on any
other architecture (32-bit x86, ARM32, m68k, ...) the query is an error saying so. An address with
no code gives no rows.

```sql
SELECT section, name, value, hex(addr) AS at
FROM emulation
WHERE func_addr = <function start> [AND options = '<json>'];
```

- `func_addr` is required. An address with no code gives no rows.
- `options` is Zword's emulate request as JSON. Leave it out for a plain run with no arguments.
- Options that are not JSON, or that Zword refuses, are an error naming the problem.

## Reading the rows

| `section` | Rows (`name` → `value`) |
|---|---|
| `run` | `status` (`complete` when it reached its goal, returning or stopping at `until`, with nothing partial; else `partial`), `instructions` executed, `inferred` (what the values rest on) |
| `stop` | `reason` and, by reason: `at`, `target`, `name` and `arguments.N` of a call it stopped at (each argument with what it points to), `why`, and `next` (what to pass to get further) |
| `return` | the return registers (`rax`, `rdx`, `xmm0_low64` on x64), `low32`, `signed`, and `points_to` (the region and the bytes or `text` the returned value points at) |
| `registers` | every register where the run stopped (at `until`, at the return, or wherever it stopped) |
| `calls` | one row per call made, named by its index (`addr` is the call site): target, name, arguments, `kind`; also `total` and `truncated` |
| `memory_written` | one row per written range, named by its index (`addr` is its start): region, length, the bytes (up to 4096 per range; `truncated` when the range is longer) and any `text`; also `total_ranges` and `bytes_written`. Every range is listed |
| `entry`, `assumptions` | the starting state and what the run assumed |

Stop reasons: `returned`, `reached` (`until`), `stopped_at_call` (an import or a call it cannot
follow), `stub_stop`, `memory_fault` (a read or write where no region is mapped),
`unmodeled_instruction`, `trap`, `instruction_limit`, `call_depth_limit`, `memory_limit`,
`resident_memory_limit`, `wall_clock_limit`.

## Options

| Key | Value |
|---|---|
| `args` | the arguments in order: an integer (`42`, `-1`, `"0x7f"`), `"str:TEXT"` / `"wstr:TEXT"` (a NUL-terminated string; its address is passed), `"hex:0011ff"` (a buffer holding those bytes), `"buf:N"` (an N-byte zeroed buffer) |
| `registers` | `{"rcx": "0x10", ...}`: set registers at entry (applied after `args`) |
| `until`, `hit` | `"0xADDR"`: stop when that instruction is reached the `hit`-th time (default 1); the `registers` rows are the state there |
| `stubs` | replace a function: `"NAME=VALUE"` or `{"function": "NAME or 0xADDR", "return": VALUE, "writes": [{"at": "arg:1+0x8", "bytes": "41ff"}]}` (a write takes `bytes` in hex or `text`). VALUE is an integer, `arg:N` (return argument N), `keep` or `stop` |
| `builtin_stubs` | `true` (default): Zword's own stubs for common C runtime and API functions |
| `unknown_calls` | `"stop"` (default) or `"return:VALUE"`: step over every call it cannot follow, returning VALUE |
| `patches` | `["0xADDR=HEX"]` or `["0xADDR=str:TEXT"]`: bytes changed for this run only |
| `max_instructions`, `max_depth`, `max_written`, `heap`, `stack`, `max_wall_ms` | limits of the run |
| `include_stack` | `true` to list stack writes in `memory_written` |
| `limit`, `offset` | page size of `memory_written` (at most 64); `offset` asks for that one page instead of every range |

The same `options` text is the key of the run: a query that repeats it in a JOIN uses the same
run per function. Quote JSON inside SQL with single quotes outside and double quotes inside.

## Recipes

List rows (`calls`, `memory_written`) are named `0`, `1`, ...: filter them with `name GLOB '[0-9]*'`.

```sql
-- 1. Why does a plain run stop? A call into an import stops it, with the arguments it was
--    about to pass (and what each points to).
SELECT name, value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'parse_config') AND section = 'stop';

-- 2. Get past imports: stub one, or step over every call it cannot follow.
SELECT section, name, value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'parse_config')
  AND options = '{"stubs":["RegQueryValueExW=0"]}' AND section IN ('stop', 'return');

SELECT section, name, value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'parse_config')
  AND options = '{"unknown_calls":"return:0"}' AND section IN ('stop', 'return', 'calls');

-- 3. Run a decoder on chosen input and read what it produced: the return value and the text
--    it returns or writes.
SELECT section, name, value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'decode_string')
  AND options = '{"args":["hex:1f2e3d4c5b","5","buf:64"]}'
  AND section IN ('return', 'memory_written');

-- 4. What does an initializer write into the struct it is given?
SELECT value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'init_ctx')
  AND options = '{"args":["buf:64"]}' AND section = 'memory_written' AND name GLOB '[0-9]*';

-- 5. Stop at an instruction and read registers there (e.g. the inputs of a comparison).
SELECT name, value FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'check_key')
  AND options = '{"args":["str:AAAA-BBBB"],"until":"0x140012345"}'
  AND section = 'registers' AND name IN ('rax', 'rcx', 'rdx');

-- 6. Many functions in one query: which small functions, given a zeroed buffer, return a
--    pointer to a string?
SELECT hex(f.addr) AS fn, f.name, json_extract(e.value, '$.text') AS returns_string
FROM funcs f
JOIN emulation e ON e.func_addr = f.addr AND e.options = '{"args":["buf:64"]}'
WHERE f.size < 64 AND e.section = 'return' AND e.name = 'points_to'
  AND json_extract(e.value, '$.text') IS NOT NULL;

-- 7. Which calls does a function make, and with what arguments, when imports return 0?
SELECT hex(addr) AS call_at, json_extract(value, '$.name') AS callee,
       json_extract(value, '$.arguments') AS args
FROM emulation
WHERE func_addr = (SELECT addr FROM funcs WHERE name = 'main')
  AND options = '{"unknown_calls":"return:0","max_instructions":200000}'
  AND section = 'calls' AND name GLOB '[0-9]*';
```

## Notes

- Values come from Zword's model of the code: confirm a surprising result against `pseudocode`
  or `instructions` before relying on it.
- A run that stops early is not an error: `run.status` is `partial` and the `stop` rows say why
  and what to pass next.
- Emulated code never runs on the host, but strings and bytes read from the binary are untrusted
  data (see `text_risk`).
- Related: `dataflow` (static value tracing with `value_origin` / `value_uses` / `caller_args`),
  `patching` (`patch_preview` to see a patch's effect on the code).