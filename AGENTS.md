# AGENTS.md — docs-symbols

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Rust, Apache-2.0. Symbol-anchored source extraction: tree-sitter resolution of a::b::c paths through modules and impls, byte-exact spans, position-independent anchor IDs (fnv1a64 over lang+path). Rust grammar only in 0.1; native-only by design (extraction is build-time). docs-core extension program (REQ-S). Published 0.1.0 2026-11-11.

| Registry | |
|---|---|
| area | docs |
| status | support |
| crates.io | `docs-symbols` |
| site | https://docs-symbols.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest | `Cargo.toml` |
| Implementation | `src/` |
| Tests (integration) | `tests/` |
| Pattern adoption notes | `PATTERN_ADOPTION.md` |
| Supply-chain policy | `deny.toml` |
| Imports registry | `supply-chain/imports.lock` |
| History | `CHANGELOG.md` |
