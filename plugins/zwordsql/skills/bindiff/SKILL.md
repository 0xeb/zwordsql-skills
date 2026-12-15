---
name: bindiff
description: Diff two builds of a binary in SQL using zwordsql --diff <old_binary> and the diff_funcs table for patch diffing and regression triage.
---

# zwordsql: SQL Binary Diffing (`--diff`)

Launch `zwordsql` with `-s <new_binary> --diff <old_binary>` to populate `diff_funcs` via `zword::bindiff`.

## Table

`diff_funcs(status, old_addr, new_addr, old_name, new_name, old_size, new_size, confidence, reason)`
- `status`: `'changed'`, `'added'`, `'removed'`, `'identical'`

## Recipes

```bash
zwordsql -s app-1.1.exe --diff app-1.0.exe -q "
  SELECT status, COUNT(*) AS cnt FROM diff_funcs GROUP BY status;
"
```

```sql
-- Inspect largest changed functions alongside their new decompilation summary
SELECT hex(d.old_addr) AS old_ea, hex(d.new_addr) AS new_ea,
       d.new_name, d.old_size, d.new_size, (d.new_size - d.old_size) AS delta,
       d.confidence, d.reason
FROM diff_funcs d
WHERE d.status = 'changed'
ORDER BY ABS(d.new_size - d.old_size) DESC
LIMIT 20;

-- Join changed functions with callers of security-sensitive imports
SELECT hex(d.new_addr) AS addr, d.new_name, c.func_name AS sensitive_api
FROM diff_funcs d
JOIN callers c ON c.caller_addr = d.new_addr
WHERE d.status IN ('changed', 'added')
  AND c.func_name IN ('CreateFileW', 'memcpy', 'strcpy', 'VirtualAlloc');
```
