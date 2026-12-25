---
name: analysis
description: High-signal multi-table SQL audit workflows for binary triage, attack-surface mapping, crypto hunting, vulnerability discovery, and untrusted-text screening in zwordsql.
---

# zwordsql: Multi-Table Analysis Workflows

## 1. 30-Second Binary Triage

```sql
SELECT key, value FROM binary;
SELECT module, COUNT(*) AS cnt FROM imports GROUP BY module ORDER BY cnt DESC LIMIT 10;
SELECT hex(addr) AS addr, name, size, confidence FROM funcs ORDER BY size DESC LIMIT 10;
SELECT * FROM coverage;  -- index status and coverage: attributed_percent, index_completeness, bounded_by (the limit to raise), coverage_reason rows
```

## 2. Crypto & Compression Hunting

```sql
SELECT c.constant_name, hex(c.hit_addr) AS at, c.func_name, c.func_size,
       (SELECT COUNT(*) FROM loops l WHERE l.func_addr = c.func_addr) AS loops
FROM v_crypto_suspects c
WHERE c.func_addr != 0
ORDER BY loops DESC, c.func_size DESC
LIMIT 20;
```

## 3. Dangerous API + Loop / Signed-Op Vulnerability Hunting

```sql
WITH risky_callers AS (
    SELECT DISTINCT caller_addr, caller_name, func_name AS api
    FROM callers
    WHERE func_name IN ('memcpy', 'memmove', 'strcpy', 'sprintf', 'ReadFile', 'CreateFileW')
)
SELECT hex(r.caller_addr) AS fn, r.caller_name, r.api,
       (SELECT COUNT(*) FROM hir_v_loops l WHERE l.func_addr = r.caller_addr) AS hir_loops,
       (SELECT COUNT(*) FROM hir_v_signed_ops s WHERE s.func_addr = r.caller_addr) AS signed_ops
FROM risky_callers r
ORDER BY hir_loops DESC, signed_ops DESC
LIMIT 20;
```

## 4. Untrusted Text / Prompt-Injection Audit

```sql
SELECT source_table, hex(addr) AS addr, risk_score, reason, substr(text, 1, 120) AS sample
FROM untrusted_text ORDER BY risk_score DESC LIMIT 20;
```
