# Pattern adoption

docs-symbols is the L0 symbol-anchored source extraction crate: resolve a
symbol path through a tree-sitter AST and return its exact span with a
position-independent anchor ID. Declared per references/adoption-format.md
in pattern-standards.

| Pattern | Status | Evidence |
|---|---|---|
| T1 | adopted | src/resolve.rs:40 (symbol paths are split and rejected as typed errors before any AST walk; extraction is total, unwrap, panic, and slicing are denied in Cargo.toml) |
