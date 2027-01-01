---
name: decompiler
description: Query Zword's 4-stage semantic pipeline (IR, SSA, SSA phis, HIR, structured AST, recovered calls/args, pseudocode with byte provenance, writable local variables, diagnostics, function summaries, and 13 hir_v_* structural views).
---

# zwordsql: Decompiler, IR, SSA & HIR

Each semantic table decompiles its function when it is queried (zwordsql keeps no copy between queries), so joining `ir`, `ssa`, `hir`, `hir_calls`, `decomp_lvars`, `func_summaries` and `pseudocode` for one `func_addr` decompiles it once per table: select only the tables you need. An address with no code gives no rows; a function Zword cannot analyse is an error.

## Semantic Tables (all require `WHERE func_addr = <addr>`)

| Table | Key Columns |
|---|---|
| `pseudocode` | `func_addr, line_num, line, addr, bytes` (per-line original instruction address & bytes; `addr` is NULL on a line no instruction produced: a declaration, a brace) |
| `ir` | `func_addr, block_addr, addr, seq, effect_idx, lift_status, op_name, bytes, effect_json` |
| `ssa` | `func_addr, block_addr, addr, effect_idx, def_id, variable, origin_kind, reads, writes, clobbers` |
| `ssa_phis` | `func_addr, block_addr, phi_def_id, variable, pred_block, input_def_id` |
| `hir` | `func_addr, node_id, parent_id, depth, block_addr, addr, kind, op_name, in_loop, in_if, is_signed, is_indirect, target_addr, text` |
| `hir_calls` | `func_addr, call_idx, call_addr, callee_addr, callee_name, kind, convention, arg_count, is_indirect, in_loop, in_if` |
| `hir_call_args` | `func_addr, call_idx, call_addr, callee_addr, callee_name, arg_idx, arg_loc, arg_value` |
| `decomp_lvars` | `func_addr, var_idx, raw_name, name (rw), kind, bits, is_arg, is_join, stack_offset` |
| `decomp_diagnostics` | `func_addr, category (issue\|assumption\|unknown), kind, addr, detail` |
| `decomp_partial_reasons` | `func_addr, part, rank, reason, code, count, addr, detail, kinds_total` |
| `func_summaries` | `func_addr, name, status, boundary_confidence, convention, param_count, returns_kind, return_reg, preserved_regs, call_count, tail_call_count, return_count, if_count, loop_count, switch_count, goto_count, unknown_count` |

Column notes:
- `ssa.variable`, `ssa_phis.variable`: a register's name (`rax`), `segment:fs`, or a state variable (`flags`, `nzcv`, `memory`, `direction_flag`).
- `hir.text`: an `if`/`while` names its condition's HIR value (`v12`, `!v12` when negated); an expression row is `v<id> = ` and Zword's HIR operation as JSON (operands are value ids); a terminator row is Zword's terminator as JSON.
- `hir.is_signed`: 1 for a signed compare (`cmp` with `slt`/`sle`/`sgt`/`sge`; `cond` reading `l`/`ge`/`le`/`g` flags), an arithmetic right shift, and a sign extension (`ext`).
- `hir_calls.callee_addr`: the target, or for a call through an import the import's slot (the `imports.addr`, as `callers` and `xrefs` give it). `callee_name` is the name the pseudocode prints, which can name a runtime function `funcs` lists as `sub_<hex>`. `convention` is Zword's name (`microsoft_x64`, `sysv_amd64`, `i386:stdcall`, ...).
- `hir_call_args.arg_loc`: the argument register, or `stack+0x<offset>`; `arg_value`: a constant in hex, else its HIR value (`v<id>`). `caller_args` gives where an argument's value comes from.
- `decomp_lvars.kind`: `param:<register>` for a parameter, else the variable's class; `name` is your name for it, else the name a saved variable type gives it (`apply_type` with a new name), else `raw_name`.
- `decomp_diagnostics`: `kind` is the issue's or assumption's name; `detail` is Zword's record of it as JSON.
- `decomp_partial_reasons`: why a function's decompilation is partial, one row per kind of gap, as
  Zword's `decompile` answer gives them (no rows for a complete function). `part` is
  `decompilation`, or `types` when saved types made the text partial; `rank` is Zword's order;
  `count` how often the reason applies; `addr` its first address (NULL when it names none); `code`
  Zword's reason code where it has one; `detail` the note of a gap with a field of its own
  (`function_end`, `landing_pads`, `x87_result`, `unwind_part`). `kinds_total` can exceed the
  rows: Zword lists at most six kinds. Requires `WHERE func_addr = <addr>`.

## 13 Canonical HIR Structural Views (+ `v_partial_decomp`)

`hir_v_calls`, `hir_v_indirect_calls`, `hir_v_loops`, `hir_v_ifs`, `hir_v_comparisons`, `hir_v_assignments`, `hir_v_derefs`, `hir_v_returns`, `hir_v_signed_ops`, `hir_v_calls_in_ifs`, `hir_v_calls_in_loops`, `hir_v_call_chains`, `hir_v_leaf_funcs`, `v_partial_decomp`.

Each view works for one function (`WHERE func_addr = ...`) or for the whole binary (no filter: it decompiles every function in `funcs`, which takes a while on a large binary).

## Recipes

```sql
-- Read typed C pseudocode with instruction provenance
SELECT line_num, hex(addr) AS insn, bytes, line
FROM pseudocode WHERE func_addr = 0x14000ca10;

-- Inspect function summary, assumptions & any unknown effects
SELECT status, convention, param_count, returns_kind, call_count, if_count, loop_count, unknown_count
FROM func_summaries WHERE func_addr = 0x14000ca10;
SELECT category, kind, hex(addr) AS at, detail FROM decomp_diagnostics WHERE func_addr = 0x14000ca10;
-- Why it is partial, in Zword's words
SELECT part, rank, reason, count, hex(addr) AS first_at FROM decomp_partial_reasons
WHERE func_addr = 0x14000ca10 ORDER BY part, rank;

-- Query SSA phi merges and lifted IR ops
SELECT hex(block_addr) AS blk, phi_def_id, variable, hex(pred_block) AS pred, input_def_id
FROM ssa_phis WHERE func_addr = 0x14000ca10 LIMIT 20;
SELECT op_name, COUNT(*) AS cnt FROM ir WHERE func_addr = 0x14000ca10 GROUP BY op_name ORDER BY cnt DESC;

-- Rename a local variable durably
UPDATE decomp_lvars SET name = 'file_handle' WHERE func_addr = 0x14000ca10 AND raw_name = 'v2';
-- (variables are renamed in functions listed in `funcs`; Zword shows variable names only there)
```
