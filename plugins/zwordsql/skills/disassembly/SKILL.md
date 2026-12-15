---
name: disassembly
description: Query functions, segments, basic blocks, CFG edges, dominators, post-dominators, natural loops, SCCs, switch tables, instructions, operands, and unexplored code ranges in zwordsql.
---

# zwordsql: Disassembly, CFG & Coverage

## Tables

| Table | Key Columns | Filter Requirement |
|---|---|---|
| `funcs` | `addr, name (rw), size, end_addr, confidence, extent_kind, evidence` | Full scan / `addr` indexed |
| `segments` | `name, start_addr, end_addr, size, perm, perm_str, file_offset, file_size` | Full scan |
| `blocks` | `func_addr, start_addr, end_addr, size, insn_count, succ_count` | `WHERE func_addr = ?` |
| `cfg_edges` | `func_addr, from_block, to_block` | `WHERE func_addr = ?` |
| `dominators` | `func_addr, block_addr, idom_addr` | `WHERE func_addr = ?` |
| `post_dominators` | `func_addr, block_addr, ipdom_addr` | `WHERE func_addr = ?` |
| `loops` / `disasm_loops` | `func_addr, header_addr, latch_addr, block_count, body_addrs` | `WHERE func_addr = ?` |
| `scc` | `func_addr, block_addr, scc_id` | `WHERE func_addr = ?` |
| `disasm_calls` | `func_addr, block_addr, call_addr, callee_addr, callee_name, disasm, is_indirect, in_loop` | `WHERE func_addr = ?` |
| `switch_tables` | `func_addr, jump_addr, table_addr, case_count, targets_json` | `WHERE func_addr = ?` |
| `instructions` | `func_addr, block_addr, addr, size, mnemonic, disasm, bytes, flow` | `WHERE func_addr = ?` |
| `instruction_operands` | `func_addr, addr, opnum, text, kind` | `WHERE func_addr = ?` |
| `unexplored_ranges` | `segment, start_addr, end_addr, size` | Full scan |

## Views & UDFs

- Views: `disasm_v_call_chains`, `disasm_v_calls_in_loops`, `disasm_v_funcs_with_loops`, `disasm_v_leaf_funcs`, `v_unexplored_code`
- UDFs: `disasm(addr)`, `disasm_range(start_addr, count)`, `disasm_func(func_addr)`, `gen_cfg_dot(func_addr)`, `func_at(addr)`, `func_start(addr)`, `func_contains(func_addr, addr)`

## Recipes

```sql
-- Largest functions with their discovery confidence and evidence
SELECT hex(addr) AS addr, name, size, confidence, extent_kind, evidence
FROM funcs ORDER BY size DESC LIMIT 15;

-- Calls inside natural loops for a target function
SELECT hex(call_addr) AS at, callee_name, disasm
FROM disasm_v_calls_in_loops WHERE func_addr = 0x14000ca10;

-- Define a missing function start manually
INSERT INTO funcs(addr, name) VALUES (0x140012340, 'manual_helper');

-- Find largest unexplored executable gaps
SELECT segment, hex(start_addr) AS start, size FROM v_unexplored_code ORDER BY size DESC LIMIT 10;
```
