---
name: types
description: Define C structs, unions, enums, and typedefs via parse_decls() or INSERT INTO types, and query types, members, enum values, function signatures, applied types, and types_v_* views in zwordsql.
---

# zwordsql: Types & Debug Info

## Tables & Views

- `types(ordinal, name, kind, size, align, member_count, definition, provenance)` — insertable via C declarations; `size`/`align` are Zword's layout for the binary's ABI (a typedef's is its target's), NULL for a type it cannot lay out
- `types_members(type_name, member_idx, member_name, member_type, offset, bit_offset, bit_width)`
- `types_enum_values(type_name, value_idx, name, value)`
- `types_func_args(func_addr, func_name, arg_idx, arg_name, arg_type, calling_conv, return_type)` — types as C (`wchar_t *`); `calling_conv` is NULL when the prototype names none (the binary's ABI applies)
- `applied_types(addr, kind, target_key, type_text, provenance)`
- Views: `types_v_structs`, `types_v_unions`, `types_v_enums`, `types_v_typedefs`, `types_v_funcs`, `types_v_inheritance`

## Recipes

```sql
-- Parse & lay out C type declarations for the binary's ABI
SELECT parse_decls('struct PacketHdr { uint32_t magic; uint16_t flags; uint16_t len; };');

-- Inspect computed ABI layout and field offsets
SELECT name, size, align, member_count FROM types_v_structs;
SELECT member_idx, member_name, member_type, offset FROM types_members WHERE type_name = 'PacketHdr' ORDER BY offset;
```
