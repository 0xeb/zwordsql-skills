---
name: re-source
description: Bottom-up recursive binary understanding, structure recovery, and durable annotation workflow in zwordsql.
---

# zwordsql: Bottom-Up Source Recovery (`re-source`)

## Recommended Loop

1. **Scope the subgraph** with `call_graph` (or `disasm_v_leaf_funcs` to start from leaf helpers):
   ```sql
   SELECT depth, hex(from_addr) AS caller, from_name, hex(to_addr) AS callee, to_name
   FROM call_graph WHERE root_addr = 0x1400019c0 AND max_depth = 3
   ORDER BY depth DESC;
   ```
2. **Inspect function summary & diagnostics** before reading full pseudocode:
   ```sql
   SELECT status, convention, param_count, returns_kind, call_count, if_count, loop_count, unknown_count
   FROM func_summaries WHERE func_addr = <ea>;
   SELECT * FROM decomp_diagnostics WHERE func_addr = <ea>;
   ```
3. **Read typed pseudocode with byte provenance** + trace tricky operands with `value_origin` / `caller_args`:
   ```sql
   SELECT line_num, hex(addr) AS insn, line FROM pseudocode WHERE func_addr = <ea>;
   ```
4. **Recover structs/enums** via `parse_decls(...)` and verify offsets in `types_members`.
5. **Commit durable annotations** (`UPDATE funcs SET name = ...`, `UPDATE names SET name = ...` for globals, `UPDATE decomp_lvars SET name = ...`, `INSERT INTO comments`, `INSERT INTO bookmarks`) so callers immediately display the recovered names on subsequent decompilations!
6. **Check coverage & history** via `annotations_history` and `v_partial_decomp`.
