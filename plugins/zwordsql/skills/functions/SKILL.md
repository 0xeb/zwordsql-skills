---
name: functions
description: Complete catalog of all 20 zwordsql scalar SQL functions (UDFs) with signatures and examples.
---

# zwordsql: Scalar SQL Function Reference

| Function | Args | Returns | Description |
|---|---:|---|---|
| `hex(addr)` | 1 | TEXT | Formats an integer address as `'0x...'`; a blob, text or real gets SQLite's `hex()` (uppercase hex of its bytes) |
| `name_at(addr)` | 1 | TEXT/NULL | Symbol, import, or user annotation at exact `addr` |
| `func_at(addr)` | 1 | TEXT/NULL | Display name of function containing `addr` |
| `func_start(addr)` | 1 | INT/NULL | Entry address of function containing `addr` |
| `func_contains(func_addr, addr)` | 2 | INT | `1` if `addr` is inside `func_addr`, else `0` |
| `disasm(addr)` | 1 | TEXT/NULL | Single decoded instruction at `addr` |
| `disasm_range(start_addr, count)` | 2 | TEXT | Linear disassembly listing of `count` instructions (1 to 64; another count is an error) |
| `disasm_func(func_addr)` | 1 | TEXT | Full CFG disassembly listing for `func_addr` (NULL where there is no code) |
| `decompile(addr)` | 1 | TEXT/NULL | Full typed C pseudocode for function at `addr`; NULL when no code is there; Zword's JSON answer when it cannot decompile |
| `xrefs_to(addr)` | 1 | TEXT (JSON) | JSON array of every incoming xref to `addr` |
| `xrefs_from(func_addr)` | 1 | TEXT (JSON) | JSON array of every outgoing xref from the function at `func_addr` (`[]` when no function starts there) |
| `gen_cfg_dot(func_addr)` | 1 | TEXT | Graphviz DOT control-flow graph, named by the function's name in effect (NULL where there is no code) |
| `resolve_data(addr)` | 1 | TEXT (JSON) | Dereferences pointer/data/string at `addr` |
| `parse_decls(c_text)` | 1 | TEXT (JSON) | Parses & stores C structs/unions/enums/typedefs; a refusal is an error |
| `apply_signatures()` | 0 | TEXT (JSON) | Runs `zword::libsig` library signature matching; a refusal (`no_sets`: no signature sets in the store) is an error |
| `apply_type(addr, var, type_or_sig [, new_name])` | 3-4 | TEXT (JSON) | `var` NULL or `''`: applies the C prototype `type_or_sig` to the function at `addr`; `var = 'global'`: types the global at `addr`; any other `var`: types that variable of the function. `new_name` also renames it (the name shows in `funcs`, `names`, `decomp_lvars` and pseudocode). Returns Zword's answer (`complete`, `partial` or `unchanged`); a refusal is an error |
| `assemble(asm_text, addr)` | 2 | TEXT (JSON) | Assembles instruction text at `addr`; text it cannot assemble is an error |
| `text_risk(text)` | 1 | INT | Prompt-injection risk score (`0..=100`) |
| `export_annotations()` | 0 | TEXT (JSON) | Exports full zword annotation set as JSON |
| `sweep(max_candidates)` | 1 | TEXT (JSON) | Sweeps up to `max_candidates` more candidates of the whole binary (resuming the sweep); returns Zword's progress, `processed_this_call` included |

`blob_concat(value)` (an aggregate from the SQL core) joins byte values (0-255) or BLOBs into one
BLOB and skips NULLs. With `hex()` it reads a byte window as hex:

```sql
SELECT hex(blob_concat(value)) FROM (
  SELECT value FROM bytes WHERE start_addr = 0x140001000 AND n = 16 ORDER BY addr);
```
