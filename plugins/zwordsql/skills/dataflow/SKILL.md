---
name: dataflow
description: Trace cross-caller argument values (caller_args), backward value origins (value_origin), forward value uses (value_uses), and run bounded CPU emulation (emulate()) directly in SQL.
---

# zwordsql: Dataflow Slicing & Emulation (Zword Superpowers)

## Tables & UDFs

| Surface | Columns / Signature | Filter Requirement |
|---|---|---|
| `caller_args` | `target_addr, arg_idx, call_addr, caller_addr, caller_name, status, value_text, raw_json` | `WHERE target_addr = ? AND arg_idx = <1..N>` |
| `value_origin` | `at_addr, what, status, origin_kind, origin_addr, value_text, raw_json` | `WHERE at_addr = ? AND what = '<arg1\|rcx\|...>'` |
| `value_uses` | `at_addr, what, use_addr, role, text, raw_json` | `WHERE at_addr = ? AND what = '<return\|rax\|...>'` |
| `emulate(addr, opts_json)` | Returns JSON `{status, return_value, memory, ...}` | Bounded CPU sandbox via `zword::emulate` |
| `resolve_data(addr)` | Returns JSON of dereferenced pointer/data/string | Single address |

## Recipes

```sql
-- What is argument 1 passed at every call site to CreateFileW?
SELECT hex(ca.call_addr) AS call_at, ca.caller_name, ca.status, ca.value_text
FROM caller_args ca
JOIN imports i ON i.addr = ca.target_addr
WHERE i.name = 'CreateFileW' AND ca.arg_idx = 1;

-- Trace backward where rcx came from at a specific instruction
SELECT status, origin_kind, hex(origin_addr) AS from_at, value_text
FROM value_origin WHERE at_addr = 0x14000ca5c AND what = 'rcx';

-- Trace forward where a call's return value is used
SELECT hex(use_addr) AS at, role, text
FROM value_uses WHERE at_addr = 0x14000ca5c AND what = 'return';

-- Run a pure decoder function inside SQL
SELECT emulate(0x140001200, '{"args":["hex:1f2e3d","3","buf:64"]}');
```
