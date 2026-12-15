---
name: patching
description: Assemble instructions, manage named binary patch sets in the writable patches table, and write patched binaries with --write-patched in zwordsql.
---

# zwordsql: Assembly & Binary Patching

## Surface

- `patches(patch_set, op_idx, addr, kind, bytes, note)` — writable `INSERT` and `DELETE` backed by `zword::patch`.
  - `kind`: `'bytes'` (hex string in `bytes`), `'asm'` (assembly text in `bytes`), or `'nop'` / `'fill'` (byte count in `bytes`).
- `assemble(asm_text, addr)` — scalar UDF returning JSON with encoded instruction bytes for the target architecture.
- CLI `--write-patched <patch_set> <output_file>` — applies a saved patch set to the binary snapshot and writes the patched copy to disk.

## Recipes

```sql
-- Assemble an instruction at a target virtual address
SELECT assemble('xor eax, eax; ret', 0x140001000);

-- Stage a patch in a named patch set
INSERT INTO patches(patch_set, op_idx, addr, kind, bytes, note)
VALUES ('bypass', 0, 0x14000ca5c, 'bytes', '9090', 'nop check');

-- Review or remove patches
SELECT patch_set, op_idx, hex(addr) AS addr, kind, bytes, note FROM patches;
DELETE FROM patches WHERE patch_set = 'bypass' AND addr = 0x14000ca5c;
```

```bash
zwordsql -s target.exe --store .zword-store --write-patched bypass target_patched.exe
```
