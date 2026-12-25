---
name: dataflow
description: Trace cross-caller argument values (caller_args), backward value origins (value_origin) and forward value uses (value_uses) directly in SQL; to run a function on chosen input, use the emulation skill.
---

# zwordsql: Dataflow Slicing (Zword Superpowers)

## Tables & Functions

| Surface | Columns / Signature | Filter Requirement |
|---|---|---|
| `caller_args` | `target_addr, arg_idx, call_addr, caller_addr, caller_name, status, value_text, raw_json` | `WHERE target_addr = ? AND arg_idx = <1..N>` |
| `value_origin` | `at_addr, what, status, origin_kind, origin_addr, value_text, raw_json`: one row per source of the value | `WHERE at_addr = ? AND what = '<arg:N\|reg:NAME\|return\|target\|store\|store-address>'` |
| `value_uses` | `at_addr, what, use_addr, role, text, raw_json`: one row per use | `WHERE at_addr = ? AND what = '<param:N\|result>'` (`param:N` at any instruction of the function, `result` at a call) |
| `resolve_data(addr)` | Returns JSON of dereferenced pointer/data/string | Single address |

## Recipes

```sql
-- What is argument 1 passed at every call site to CreateFileW?
SELECT hex(ca.call_addr) AS call_at, ca.caller_name, ca.status, ca.value_text
FROM caller_args ca
JOIN imports i ON i.addr = ca.target_addr
WHERE i.name = 'CreateFileW' AND ca.arg_idx = 1;

-- Trace backward: where argument 2 of the call at an address comes from
SELECT status, origin_kind, hex(origin_addr) AS from_at, value_text
FROM value_origin WHERE at_addr = 0x14000ca5c AND what = 'arg:2';

-- ... or a register as that instruction reads it
SELECT origin_kind, value_text
FROM value_origin WHERE at_addr = 0x14000ca5c AND what = 'reg:rcx';

-- Trace forward: where the call's result goes, and where parameter 1 goes
SELECT hex(use_addr) AS at, role, text
FROM value_uses WHERE at_addr = 0x14000ca5c AND what = 'result';
SELECT hex(use_addr) AS at, role, text
FROM value_uses WHERE at_addr = 0x140001200 AND what = 'param:1';
```

An address with no code (data, or outside the binary) gives no rows. A `what` Zword does not
know, or an argument number out of range, is an error that names the accepted forms.

To run a function and see the values it actually computes for chosen inputs, use the `emulation` skill (the `emulation` table).
