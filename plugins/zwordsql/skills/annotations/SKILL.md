---
name: annotations
description: Durably rename functions and local variables, add/edit/delete comments and bookmarks, inspect annotation revision history, and export/import annotation packages in zwordsql.
---

# zwordsql: Durable Annotations & History

All writes land atomically in Zword's revisioned `annotations/v1/` log inside `--store`, so edits survive restarts and stay live-synchronized bidirectionally with `zword`, `zword-mcp`, and `zword-gui` (a warm `zwordsql --http` server sees external writes on the next query).

## Writable Surfaces

- `UPDATE funcs SET name = 'parse_header' WHERE addr = 0x14000ca10;`
- `INSERT INTO funcs(addr, name) VALUES (0x140012340, 'manual_fn');`
- `INSERT INTO comments(addr, comment, kind) VALUES (0x14000ca10, 'detects BOM', 'function_comment');` (`kind` = `address_comment` or `function_comment`)
- `UPDATE comments SET comment = '...' WHERE addr = 0x14000ca10;` / `DELETE FROM comments WHERE addr = ...;`
- `INSERT INTO bookmarks(addr, description) VALUES (0x14000ca10, 'BOM parser');` (+ `UPDATE` / `DELETE`)
- `UPDATE decomp_lvars SET name = 'file_handle' WHERE func_addr = 0x14000ca10 AND raw_name = 'v2';`

## Audit & Interchange

```sql
-- Review append-only annotation history
SELECT revision, by, author, edit_count, summary FROM annotations_history ORDER BY revision DESC LIMIT 20;

-- Export JSON inline via UDF
SELECT export_annotations();
```

```bash
# CLI export / import across stores or machines
zwordsql -s target.exe --store .zword-store --export-annotations notes.json
zwordsql -s target.exe --store .other-store --import-annotations notes.json --replace
```
