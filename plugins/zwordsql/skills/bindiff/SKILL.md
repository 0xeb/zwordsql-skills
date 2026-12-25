---
name: bindiff
description: Diff two builds of a binary in SQL using zwordsql --diff <old_binary> and the diff_funcs table for patch diffing and regression triage.
---

# zwordsql: SQL Binary Diffing (`--diff`)

Launch `zwordsql` with `-s <new_binary> --diff <old_binary>` to populate `diff_funcs` via `zword::bindiff`.

## Table

`diff_funcs(status, old_addr, new_addr, old_name, new_name, old_size, new_size, similarity, confidence, basis, changes)`

Every function of both builds, one row each (a matched pair is one row):
- `status`: `'changed'` and `'identical'` (matched pairs), `'added'` (new build only), `'removed'`
  (old build only), `'unmatched'` (one of a group of look-alikes Zword leaves unpaired).
- The side a function is not on is NULL (`old_*` for `added`, `new_*` for `removed`). A name is NULL
  where that build names the function nowhere (a stripped build): `func_at(new_addr)` gives the name
  `funcs` shows for the new build (the `-s` binary). Sizes are given
  for matched pairs, `added` and `removed`; Zword gives none for `unmatched` functions.
- `similarity` and `confidence` run 0 to 1000; `basis` says what the match rests on
  (`exact_code`, `structure`, a name, ...); `changes` lists what differs in a changed pair.
- Two builds Zword cannot compare (different format or architecture) are an error.

## Recipes

```bash
zwordsql -s app-1.1.exe --diff app-1.0.exe -q "
  SELECT status, COUNT(*) AS cnt FROM diff_funcs GROUP BY status;
"
```

```sql
-- Inspect largest changed functions alongside their new decompilation summary
SELECT hex(d.old_addr) AS old_ea, hex(d.new_addr) AS new_ea,
       COALESCE(d.new_name, func_at(d.new_addr)) AS new_name,
       d.old_size, d.new_size, (d.new_size - d.old_size) AS delta,
       d.similarity, d.changes
FROM diff_funcs d
WHERE d.status = 'changed'
ORDER BY d.similarity ASC, ABS(d.new_size - d.old_size) DESC
LIMIT 20;

-- Join changed functions with callers of security-sensitive imports
SELECT hex(d.new_addr) AS addr, COALESCE(d.new_name, func_at(d.new_addr)) AS new_name,
       c.func_name AS sensitive_api
FROM diff_funcs d
JOIN callers c ON c.caller_addr = d.new_addr
WHERE d.status IN ('changed', 'added')
  AND c.func_name IN ('CreateFileW', 'memcpy', 'strcpy', 'VirtualAlloc');
```
