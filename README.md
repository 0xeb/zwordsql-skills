# zwordsql-skills

Claude Code / Copilot CLI and Codex plugin packaging for **zwordsql**, a live SQL interface to the pure-Rust [Zword](https://zword.to/) reverse engineering engine built on [libxsql-rs](https://github.com/0xeb/libxsql-rs).

## Prerequisites

- **`zwordsql`** built (`cargo build --release --manifest-path zwordsql/Cargo.toml`) and placed on your `PATH`. No external RE tool, JVM, or Python runtime is required.
- Verify: `zwordsql --version`

## Installation

### Claude Code / Copilot CLI

```bash
/plugin marketplace add ./zwordsql-skills
```

Then install the `zwordsql` plugin from that marketplace.

### Codex

Use the plugin packaging, not a flat copy into `~/.codex/skills`. The plugin path preserves the `zwordsql` namespace so generic skill names like `xrefs`, `data`, `types`, and `decompiler` do not collide with sibling XSQL skill packs (`idasql-skills`, `bnsql-skills`, `ghidrasql-skills`).

#### Home-local install

1. Copy the plugin directory into your home plugins folder:

```bash
mkdir -p ~/plugins
cp -R zwordsql-skills/plugins/zwordsql ~/plugins/
```

2. Create or update `~/.agents/plugins/marketplace.json` so it includes:

```json
{
  "name": "xsql",
  "interface": {
    "displayName": "XSQL"
  },
  "plugins": [
    {
      "name": "zwordsql",
      "source": {
        "source": "local",
        "path": "./plugins/zwordsql"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Reverse Engineering"
    }
  ]
}
```

3. Restart Codex.

The Codex plugin manifest lives at `plugins/zwordsql/.codex-plugin/plugin.json`, and the skills live under `plugins/zwordsql/skills/`.

#### Repo-local install

Keep this checkout where it is and use the bundled marketplace file at `.agents/plugins/marketplace.json`. Codex resolves `./plugins/zwordsql` relative to the repo root.

## Compatibility

- `SKILL.md` is the canonical skill contract and remains the source of truth.
- Dual plugin manifests (`.claude-plugin/` and `.codex-plugin/`) live side by side so Claude Code, GitHub Copilot CLI, and Codex share the exact same skill set without renaming skills.

## Skills (16)

| Skill | Description | When to Use |
|---|---|---|
| `connect` | CLI, HTTP background server, `--connect`, `--store`, `--image`, `--diff`, `--sweep`, routing | Starting a session, background `--http` server, persistent `--store`, pragmas |
| `disassembly` | Functions, segments, CFG, dominators, post-dominators, loops, SCCs, switch tables, instructions | Disassembly, CFG structure, loop/dominator queries, unexplored code gaps |
| `data` | Strings, mapped bytes, wildcard byte/insn/constant search, PE resources, `resolve_data()` | String/byte/crypto-constant hunting, PE resource inspection |
| `grep` | Unified entity discovery (`grep`, `names`, `symbols`, `exports`, `imports`, `entities`, `signatures`) | Finding any named entity or running `apply_signatures()` |
| `xrefs` | Cross-references, data refs, bounded call graphs, shortest paths, `callers`/`callees`/`string_refs` | Caller/callee graphs, reachability paths from entry to sensitive APIs |
| `decompiler` | Full 4-stage pipeline (`ir`, `ssa`, `ssa_phis`, `hir`, `hir_calls`, `hir_call_args`, `pseudocode`, `decomp_lvars`, `decomp_diagnostics`, `decomp_partial_reasons`, `func_summaries`) + 13 `hir_v_*` views | Decompiling functions, auditing IR/SSA/HIR structure, renaming locals |
| `dataflow` | Cross-caller `caller_args`, backward `value_origin`, forward `value_uses` | Recovering constant arguments across callers, tracing where values come from and go |
| `emulation` | The `emulation` table: arguments and buffers, import stubs, `until` stops, return values, written memory, batch runs | Running decoders and initializers on chosen input, reading registers mid-function |
| `oo-metadata` | C++ RTTI/vtables (`cpp_*`), Mach-O ObjC (`objc_*`), Swift (`swift_types`), `go_funcs`, `macho_fixups` | Class hierarchy recovery, vtable slot mapping, Apple/Go metadata |
| `annotations` | Durable writes (`names`, `funcs.name`, `comments`, `bookmarks`, `decomp_lvars`), the `annotations` table, `annotations_history`, export/import | Renaming, commenting, bookmarking, reviewing revision history, moving annotations |
| `types` | `types`, `types_members`, `types_enum_values`, `types_func_args`, `applied_types`, `parse_decls()`, `types_v_*` | Defining C structs/unions/enums/typedefs and inspecting ABI layouts |
| `patching` | Writable `patches`, `patch_preview`, `assemble()`, `--write-patched` | Assembling instructions, managing patch sets, emitting patched binaries |
| `bindiff` | `--diff <old>` & `diff_funcs` SQL patch diffing | Comparing two builds and triaging changed/added/removed functions |
| `functions` | Complete catalog of all 20 `zwordsql` scalar UDFs (including `apply_type`) | Looking up any `zwordsql` SQL function signature |
| `analysis` | Multi-table audit & security hunting recipes (`v_crypto_suspects`, `untrusted_text`, `v_partial_decomp`) | Rapid triage, crypto/vulnerability hunting, prompt-injection screening |
| `re-source` | Bottom-up binary understanding, structure recovery, and durable annotation workflow | Systematic function-by-function source recovery |

## Example Prompts

```text
/zwordsql:connect Open C:\Windows\System32\drivers\cng.sys in background HTTP mode and orient the binary.
/zwordsql:decompiler Decompile 0x180009b70, inspect its func_summaries and hir_v_calls, and explain what it does.
/zwordsql:analysis Find functions with loops that reference crypto constants or call dangerous memory APIs.
/zwordsql:bindiff Diff app-1.1.exe against app-1.0.exe and show the largest changed functions.
```

## Notes

- Use plugin-based installation rather than flat copies so `zwordsql` skills stay cleanly namespaced alongside `idasql`, `bnsql`, and `ghidrasql`.
- All writes go straight into `--store` and survive restarts; share the same `--store` across `zwordsql`, `zword`, `zword-mcp`, and `zword-gui`.

## Links

- [zwordsql](https://github.com/0xeb/zwordsql) — SQL CLI and HTTP server
- [Zword](https://zword.to/) — embedded Rust RE engine
- [libxsql-rs](https://github.com/0xeb/libxsql-rs) — Rust SQLite virtual table framework
