---
name: functions
description: Complete catalog of all 20 zwordsql scalar SQL functions (UDFs) with signatures and examples.
---

# zwordsql: Scalar SQL Function Reference

| Function | Args | Returns | Description |
|---|---:|---|---|
| `hex(addr)` | 1 | TEXT | Formats integer address as `'0x...'` |
| `name_at(addr)` | 1 | TEXT/NULL | Symbol, import, or user annotation at exact `addr` |
| `func_at(addr)` | 1 | TEXT/NULL | Display name of function containing `addr` |
| `func_start(addr)` | 1 | INT/NULL | Entry address of function containing `addr` |
| `func_contains(func_addr, addr)` | 2 | INT | `1` if `addr` is inside `func_addr`, else `0` |
| `disasm(addr)` | 1 | TEXT/NULL | Single decoded instruction at `addr` |
| `disasm_range(start_addr, count)` | 2 | TEXT | Linear disassembly listing (`1..=64` instructions) |
| `disasm_func(func_addr)` | 1 | TEXT | Full CFG disassembly listing for `func_addr` |
| `decompile(addr)` | 1 | TEXT | Full typed C pseudocode for function at `addr` |
| `xrefs_to(addr)` | 1 | TEXT (JSON) | JSON array of incoming xrefs to `addr` |
| `xrefs_from(func_addr)` | 1 | TEXT (JSON) | JSON array of outgoing xrefs from `func_addr` |
| `gen_cfg_dot(func_addr)` | 1 | TEXT | Graphviz DOT control-flow graph |
| `resolve_data(addr)` | 1 | TEXT (JSON) | Dereferences pointer/data/string at `addr` |
| `parse_decls(c_text)` | 1 | TEXT (JSON) | Parses & stores C structs/unions/enums/typedefs |
| `apply_signatures()` | 0 | TEXT (JSON) | Runs `zword::libsig` library signature matching |
| `assemble(asm_text, addr)` | 2 | TEXT (JSON) | Assembles instruction text at `addr` |
| `emulate(addr, opts_json)` | 2 | TEXT (JSON) | Bounded CPU emulation of `addr` |
| `text_risk(text)` | 1 | INT | Prompt-injection risk score (`0..=100`) |
| `export_annotations()` | 0 | TEXT (JSON) | Exports full zword annotation set as JSON |
| `sweep(max_candidates)` | 1 | TEXT (JSON) | Runs a bounded whole-binary sweep slice |
