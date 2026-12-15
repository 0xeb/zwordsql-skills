---
name: oo-metadata
description: Query recovered C++ RTTI classes, inheritance bases, vtables, vtable slots, Mach-O Objective-C classes/methods, Swift types, Go pclntab functions, and Mach-O chained fixups in zwordsql.
---

# zwordsql: C++, ObjC, Swift, Go & Mach-O Metadata

## Tables & Views

- **C++ RTTI (MSVC & Itanium):**
  - `cpp_classes(class_idx, name, raw_name, abi, source, kind, type_info_addr, vtable_count, base_count)`
  - `cpp_bases(class_name, base_name, offset, is_virtual, is_public, is_direct, evidence_addr)`
  - `cpp_vtables(vtable_addr, class_name, subobject_offset, slot_count, end_reason, source, store_count)`
  - `cpp_vtable_slots(vtable_addr, class_name, slot_idx, target_addr, target_name, kind)`
  - Views: `v_cpp_hierarchy`, `types_v_inheritance`
- **Apple Mach-O ObjC & Swift:**
  - `objc_classes(name, superclass, addr, method_count, ivar_count)`
  - `objc_methods(class_name, selector, types, imp_addr, is_class_method)`
  - `swift_types(name, kind, addr, field_count, method_count)`
  - `macho_fixups(slot_addr, kind, target_addr, symbol, addend)`
- **Go Runtime:**
  - `go_funcs(addr, end_addr, size, name)`

## Recipes

```sql
-- Inspect C++ class hierarchy and vtables
SELECT class_name, base_name, base_offset, hex(vtable_addr) AS vtable, slot_count
FROM v_cpp_hierarchy LIMIT 30;

-- List all virtual methods of a recovered C++ class
SELECT slot_idx, hex(target_addr) AS addr, target_name, kind
FROM cpp_vtable_slots WHERE class_name LIKE '%Window%' ORDER BY vtable_addr, slot_idx;

-- Mach-O ObjC methods whose selector mentions Auth/Crypt
SELECT class_name, selector, hex(imp_addr) AS imp
FROM objc_methods WHERE selector LIKE '%Auth%' OR selector LIKE '%Crypt%';
```
