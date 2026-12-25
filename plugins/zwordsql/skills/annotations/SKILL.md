---
name: annotations
description: Durably rename functions, globals and local variables, add/edit/delete comments and bookmarks, list every saved annotation (notes, tags), inspect revision history, and export/import annotation packages in zwordsql.
---

# zwordsql: Durable Annotations & History

All writes land atomically in Zword's revisioned `annotations/v1/` log inside `--store`, so edits survive restarts and stay live-synchronized bidirectionally with `zword`, `zword-mcp`, and `zword-gui` (a warm `zwordsql --http` server sees external writes on the next query).

## Writable Surfaces

- `UPDATE names SET name = 'g_config' WHERE addr = 0x140029000;` renames any address: a function, an import thunk, a global. `names` has one row per address (`addr, name, kind, detail`) showing the name in effect.
  - At a function start the name is the function's name, the same one `funcs.name` shows and writes; elsewhere it is a global name.
  - `INSERT INTO names(addr, name) VALUES (...)` names an address that has no name yet.
  - `DELETE FROM names WHERE addr = ...` removes your name; the binary's own name shows again (a binary-given name cannot be deleted, nor a saved type's: change that with `apply_type`).
  - `UPDATE` changes rows that exist: an address with no name has no row, so name it with `INSERT`.
  - After a rename, `kind` is `user_function` or `user_global` and `detail` holds the binary's name it replaced.
- `UPDATE funcs SET name = 'parse_header' WHERE addr = 0x14000ca10;`
- `INSERT INTO funcs(addr, name) VALUES (0x140012340, 'manual_fn');` defines a function start.
- `INSERT INTO comments(addr, comment, kind) VALUES (0x14000ca10, 'detects BOM', 'function_comment');` (`kind` = `address_comment` or `function_comment`)
- `UPDATE comments SET comment = '...' WHERE addr = 0x14000ca10;` / `DELETE FROM comments WHERE addr = ...;`
- `INSERT INTO bookmarks(addr, description) VALUES (0x14000ca10, 'BOM parser');` (+ `UPDATE` / `DELETE`)
- `UPDATE decomp_lvars SET name = 'file_handle' WHERE func_addr = 0x14000ca10 AND raw_name = 'v2';`

Names follow Zword's rules and are refused with an error otherwise: letters, digits and `_ $ . : @ ? ~ < >`, not starting with a digit, not a generated form (`sub_<hex>`, `v<n>`, ...), and not a name you already gave another address. A name the binary itself uses elsewhere (an import, an export, a symbol) is not checked: giving it to another function makes two addresses show the same name, so pick a distinct one.

A name, comment or bookmark for an address outside the binary (no segment contains it) is refused, so a mistyped address is never saved. `DELETE` still removes such an entry written by another Zword client.

## Audit & Interchange

```sql
-- Every saved entry, including notes and tags other Zword tools leave
SELECT kind, key, hex(addr) AS addr, value, by, author, revision FROM annotations ORDER BY revision DESC;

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
