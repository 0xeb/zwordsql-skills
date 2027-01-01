---
name: grep
description: Search named entities across functions, symbols, imports, exports, strings, comments, and annotations using zwordsql's grep table and entities view.
---

# zwordsql: Unified Entity Search (`grep`)

## Tables & Views

- `grep(pattern, entity_type, addr, name, detail)` — requires `WHERE pattern = '<substring>'` (case-insensitive as Zword's string search is, Unicode lower case, across funcs (your names and saved signatures' included), index names, imports, your global names (`user_global`), strings, comments, notes, tags).
- `entities(addr, name, entity_type)` — union across `funcs`, `imports`, `exports`, `entries`, `segments`.
- `names(addr, name, kind, detail)` — one row per named address (every function, import, thunk and symbol), showing the name in effect: your name if you gave one (`kind` `user_function` / `user_global`), else a saved type's name (`signature`: a function prototype's, `typed_global`: a typed global's, e.g. from `apply_type` with a new name or debug info), else the binary's. Writable: see the `annotations` skill. Aliases sharing an address are listed in `exports` / `symbols`.
- `symbols(table_name, sym_idx, addr, size, name, demangled, kind, binding, role, section, library)` — raw ELF/Mach-O symbol tables.
- `exports(ordinal, addr, name, forwarder)` — PE export directory or ELF/Mach-O exports.
- `imports(addr, name, ordinal, module, module_idx, is_delay)` — ordinary and PE delay-load imports; `addr` is the import's slot. An import by ordinal only is named `ordinal#N` with `ordinal` N; `ordinal` is NULL for an import by name.
- `signatures(addr, status, name, library, confidence, raw_json)` — every stored `zword::libsig` match after `apply_signatures()`: `status` is `matched` (with its `name`), `ambiguous` or `rejected`; `library` is the signature set; `confidence` is `high`/`medium`/`low`. No rows until signatures are applied.

## Recipes

```sql
-- Fast cross-entity substring search
SELECT entity_type, hex(addr) AS addr, name, detail
FROM grep WHERE pattern = 'crypt' LIMIT 30;

-- Inspect PE delay-load imports
SELECT module, name, hex(addr) AS iat FROM imports WHERE is_delay = 1;

-- Run FLIRT-like library signature matching and list hits
SELECT apply_signatures();
SELECT hex(addr) AS addr, name, library, confidence FROM signatures LIMIT 20;
```
