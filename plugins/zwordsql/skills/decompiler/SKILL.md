---
name: decompiler
description: Query Zword's 4-stage semantic pipeline (IR, SSA, SSA phis, HIR, structured AST, recovered calls/args, pseudocode with byte provenance, writable local variables, diagnostics, function summaries, and 13 hir_v_* structural views).
---

# zwordsql: Decompiler, IR, SSA & HIR

All semantic tables share a per-function cached `zword::decompile::pipeline::Output`, so joining `ir`, `ssa`, `hir`, `hir_calls`, `decomp_lvars`, `func_summaries`, and `pseudocode` for the same `func_addr` lifts and decompiles **once**.

## Semantic Tables (all require `WHERE func_addr = <addr>`)

| Table | Key Columns |
|---|---|
| `pseudocode` | `func_addr, line_num, line, addr, bytes` (per-line original instruction address & bytes!) |
| `ir` | `func_addr, block_addr, addr, seq, effect_idx, lift_status, op_name, bytes, effect_json` |
| `ssa` | `func_addr, block_addr, addr, effect_idx, def_id, variable, origin_kind, reads, writes, clobbers` |
| `ssa_phis` | `func_addr, block_addr, phi_def_id, variable, pred_block, input_def_id` |
| `hir` | `func_addr, node_id, parent_id, depth, block_addr, addr, kind, op_name, in_loop, in_if, is_signed, is_indirect, target_addr, text` |
| `hir_calls` | `func_addr, call_idx, call_addr, callee_addr, callee_name, kind, convention, arg_count, is_indirect, in_loop, in_if` |
| `hir_call_args` | `func_addr, call_idx, call_addr, callee_addr, callee_name, arg_idx, arg_loc, arg_value` |
| `decomp_lvars` | `func_addr, var_idx, raw_name, name (rw), kind, bits, is_arg, is_join, stack_offset` |
| `decomp_diagnostics` | `func_addr, category (issue\|assumption\|unknown), kind, addr, detail` |
| `func_summaries` | `func_addr, name, status, boundary_confidence, convention, param_count, returns_kind, return_reg, preserved_regs, call_count, tail_call_count, return_count, if_count, loop_count, switch_count, goto_count, unknown_count` |

## 13 Canonical HIR Structural Views (+ `v_partial_decomp`)

`hir_v_calls`, `hir_v_indirect_calls`, `hir_v_loops`, `hir_v_ifs`, `hir_v_comparisons`, `hir_v_assignments`, `hir_v_derefs`, `hir_v_returns`, `hir_v_signed_ops`, `hir_v_calls_in_ifs`, `hir_v_calls_in_loops`, `hir_v_call_chains`, `hir_v_leaf_funcs`, `v_partial_decomp`.

## Recipes

```sql
-- Read typed C pseudocode with instruction provenance
SELECT line_num, hex(addr) AS insn, bytes, line
FROM pseudocode WHERE func_addr = 0x14000ca10;

-- Inspect function summary, assumptions & any unknown effects
SELECT status, convention, param_count, returns_kind, call_count, if_count, loop_count, unknown_count
FROM func_summaries WHERE func_addr = 0x14000ca10;
SELECT category, kind, hex(addr) AS at, detail FROM decomp_diagnostics WHERE func_addr = 0x14000ca10;

-- Query SSA phi merges and lifted IR ops
SELECT hex(block_addr) AS blk, phi_def_id, variable, hex(pred_block) AS pred, input_def_id
FROM ssa_phis WHERE func_addr = 0x14000ca10 LIMIT 20;
SELECT op_name, COUNT(*) AS cnt FROM ir WHERE func_addr = 0x14000ca10 GROUP BY op_name ORDER BY cnt DESC;

-- Rename a local variable durably
UPDATE decomp_lvars SET name = 'file_handle' WHERE func_addr = 0x14000ca10 AND raw_name = 'v2';
```
