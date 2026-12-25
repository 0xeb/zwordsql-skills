---
name: xrefs
description: Analyze callers, callees, data references, bounded call graphs, and shortest call paths between functions in zwordsql.
---

# zwordsql: Cross-References & Call Graphs

## Tables & Views

| Surface | Columns | Filter / Notes |
|---|---|---|
| `xrefs` | `from_addr, to_addr, is_code, ref_type, from_func_addr` | Indexed on `to_addr`, `from_addr`, `from_func_addr` |
| `data_refs` | `from_addr, to_addr, from_func_addr, from_func_name, ref_type` | Non-code references (`data_addr`, `data_read`, `data_write`, `data_rw` (read and written by one instruction), `data_ptr`) |
| `call_graph` | `root_addr, from_addr, from_name, to_addr, to_name, depth` (hidden: `max_depth`) | `WHERE root_addr = ? [AND max_depth = ?]` |
| `shortest_path` | `from_addr, to_addr, step, node_addr, node_name` | `WHERE from_addr = ? AND to_addr = ?` |
| `callers` (view) | `func_addr, func_name, call_addr, caller_addr, caller_name, kind` | Code refs into `func_addr` |
| `callees` (view) | `func_addr, func_name, call_addr, callee_addr, callee_name, kind` | Code refs out of `func_addr` |
| `string_refs` (view) | `string_addr, content, encoding, ref_from_addr, func_addr, func_name` | Joins `strings` × `xrefs` × `funcs` |

## Recipes

```sql
-- Top 10 most-called targets
SELECT hex(func_addr) AS target, func_name, COUNT(*) AS caller_cnt
FROM callers GROUP BY func_addr ORDER BY caller_cnt DESC LIMIT 10;

-- Shortest call path from entry point to a sensitive API
SELECT step, hex(node_addr) AS addr, node_name
FROM shortest_path sp, entries e, imports i
WHERE e.ordinal = 0 AND i.name = 'CreateFileW'
  AND sp.from_addr = e.addr AND sp.to_addr = i.addr
ORDER BY step;

-- Functions calling BOTH CreateFileW and ReadFile
SELECT DISTINCT c1.caller_addr, hex(c1.caller_addr) AS addr, c1.caller_name
FROM callers c1
JOIN callers c2 ON c2.caller_addr = c1.caller_addr
WHERE c1.func_name = 'CreateFileW' AND c2.func_name = 'ReadFile';
```
