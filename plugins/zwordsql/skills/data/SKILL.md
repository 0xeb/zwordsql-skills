---
name: data
description: Query strings, raw mapped bytes, wildcard byte search, instruction pattern search, crypto/magic constant search, PE resources, and data dereferencing in zwordsql.
---

# zwordsql: Data, Strings, Search & Resources

## Tables

| Table | Key Columns | Required Filter |
|---|---|---|
| `strings` | `addr, length, encoding, section, evidence, confidence, content` | Optional (`addr` indexed; NULL for a string in no mapped section) |
| `bytes` | `addr, value` (hidden: `start_addr, n`) | `WHERE start_addr = ? AND n = ?` |
| `byte_search` | `pattern, addr, file_offset, func_addr, section, matched_bytes` | `WHERE pattern = '<hex ?? ...>'` |
| `insn_search` | `pattern, addr, func_addr, section, disasm, bytes` | `WHERE pattern = '<e.g. call ->CreateFileW>'` |
| `const_search` | `query, constant_name, addr, func_addr, section, place, value_hex, disasm` | Optional (`query = '0x...'` a number, a well-known name, or `'*'` every name; no filter = `'*'`) |
| `pe_resources` | `res_type, res_id, lang, rva, size, code_page` | Optional |

Search tables return every hit (they page through Zword's answer; a `LIMIT` stops early). A
search Zword cannot run (an input with no sections, a malformed pattern, an unknown constant
name) fails the statement with Zword's message.

`const_search` names are Zword's well-known constants: `crc32`, `crc32c`, `crc64`, `md5_init`,
`md5_t`, `sha1_init`, `sha1_k`, `sha256_init`, `sha256_k`, `sha512_init`, `sha512_k`, `sha3_rc`,
`aes_sbox`, `aes_inv_sbox`, `aes_te0`, `aes_rcon`, `chacha_sigma`, `tea_delta`, `blowfish_p`,
`fnv`, `murmur3`, `siphash`, `zlib`, `base64_alphabet`, and the file magics `magic_gzip`,
`magic_zip`, `magic_xz`, `magic_zstd`, `magic_lz4`, `magic_bzip2`, `magic_png`, `magic_elf`,
`magic_sqlite`, `magic_7z`. `place` is how the value was found (`immediate`, `address`,
`materialized`, `displacement`, `data`); `value_hex` is the value at a code hit and the matched
bytes at a data hit; `disasm` is the instruction text of a code hit. `v_crypto_suspects` is the
`'*'` scan without the file magics.

## Recipes

```sql
-- High-confidence strings matching a keyword with their referencing functions
SELECT hex(string_addr) AS str_addr, content, hex(func_addr) AS fn, func_name
FROM string_refs WHERE content LIKE '%http%' LIMIT 25;
-- string_refs lists every string Zword found, low-confidence ones too (short runs of code bytes
-- that read as text): join strings on string_addr = addr and filter on confidence to drop them.

-- Wildcard prologue byte search
SELECT hex(addr) AS hit, hex(func_addr) AS fn, section, matched_bytes
FROM byte_search WHERE pattern = '48 83 EC ??' LIMIT 20;

-- Semantic instruction search
SELECT hex(addr) AS hit, hex(func_addr) AS fn, disasm
FROM insn_search WHERE pattern = 'call ->CreateFileW' LIMIT 20;

-- Crypto / hash constant triage
SELECT constant_name, hex(hit_addr) AS at, func_name, func_size, value_hex
FROM v_crypto_suspects LIMIT 25;

-- Read 16 raw bytes at an address and dereference data at an address
SELECT hex(addr), printf('%02x', value) AS b FROM bytes WHERE start_addr = 0x140001000 AND n = 16;
SELECT resolve_data(0x140029000);
```
