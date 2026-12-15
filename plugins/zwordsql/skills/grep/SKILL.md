---
name: grep
description: Search named entities across functions, symbols, imports, exports, strings, comments, and annotations using zwordsql's grep table and entities view.
---

# zwordsql: Unified Entity Search (`grep`)

## Tables & Views

- `grep(pattern, entity_type, addr, name, detail)` — requires `WHERE pattern = '<substring>'` (case-insensitive across funcs, names, imports, strings, comments, notes, tags).
- `entities(addr, name, entity_type)` — union across `funcs`, `imports`, `exports`, `entries`, `segments`.
- `names(addr, name, kind, is_public, detail)` — indexed symbols + user annotations.
- `symbols(table_name, sym_idx, addr, size, name, demangled, kind, binding, role, section, library)` — raw ELF/Mach-O symbol tables.
- `exports(ordinal, addr, name, forwarder)` — PE export directory or ELF/Mach-O exports.
- `imports(addr, name, ordinal, module, module_idx, is_delay)` — ordinary and PE delay-load imports.
- `signatures(addr, name, library, confidence, raw_json)` — `zword::libsig` library matches.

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
