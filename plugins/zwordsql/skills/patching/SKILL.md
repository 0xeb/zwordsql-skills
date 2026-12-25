---
name: patching
description: Assemble instructions, manage named binary patch sets in the writable patches table, preview what a set changes, and write patched binaries with --write-patched in zwordsql.
---

# zwordsql: Assembly & Binary Patching

## Surface

- `patches(patch_set, op_idx, addr, kind, bytes, note)` — writable `INSERT` and `DELETE` backed by `zword::patch`.
  - Insert `patch_set`, `addr`, `kind` and `bytes`: `kind` is `'bytes'` (hex string in `bytes`), `'asm'` (assembly text in `bytes`), or `'nop'` / `'fill'` (byte count in `bytes`; a NOP fill). Any other kind is an error.
  - Zword numbers each operation (`op_idx`) and writes its `note` (e.g. a warning about the bytes it replaces); an `INSERT` that sets either is an error.
  - Reading back, `bytes` is the encoded bytes of every kind; `kind` is `bytes`, `fill` (for `nop` and `fill`) or `asm:<text>`.
- `patch_preview(patch_set, func_addr, view, line_num, line, status)` — what a patch set changes in every function it touches, before writing: unified diff lines (`-` original, `+` patched) per `view`: `disassembly` and `pseudocode` of each function it touches, a disassembly window for code no function holds, and `bytes`, the exact bytes each operation changes (the only view for a data patch). `func_addr` is the function, or the patch address outside any function. A view Zword cannot diff (a side it cannot analyse or decompile, or sides too different for a line diff) is one row with `line_num` 0, the reason in `line` and Zword's status in `status`; the other views and functions are still shown. Requires `WHERE patch_set = '<name>'`; an unknown set, or Zword busy with another preview, is an error.
- `assemble(asm_text, addr)` — scalar UDF returning JSON with encoded instruction bytes for the target architecture.
- CLI `--write-patched <patch_set> <output_file>` — applies a saved patch set to the binary snapshot and writes the patched copy to disk.

## Recipes

```sql
-- Assemble an instruction at a target virtual address
SELECT assemble('xor eax, eax; ret', 0x140001000);

-- Stage a patch in a named patch set
INSERT INTO patches(patch_set, addr, kind, bytes)
VALUES ('bypass', 0x14000ca5c, 'bytes', '9090');

-- See what the set does before writing the patched file
SELECT hex(func_addr) AS fn, view, line FROM patch_preview
WHERE patch_set = 'bypass' ORDER BY func_addr, view, line_num;

-- Review or remove patches
SELECT patch_set, op_idx, hex(addr) AS addr, kind, bytes, note FROM patches;
DELETE FROM patches WHERE patch_set = 'bypass' AND addr = 0x14000ca5c;
```

```bash
zwordsql -s target.exe --store .zword-store --write-patched bypass target_patched.exe
```
