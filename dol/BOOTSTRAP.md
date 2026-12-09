# DOL Bootstrapping

> 🎯 **Future target.** A DOL compiler written in DOL is a long-term goal for the project, not a shipped feature.

The path to a self-hosted DOL toolchain passes through three stages:

```
Stage 0: Rust Bootstrap Compiler        — exists (src/)
         └─ Hand-written Rust implementation

Stage 1: DOL Source Files               — planned
         └─ DOL sources describing the compiler (AST, lexer, parser, …)

Stage 2: Generated Rust                 — 🎯 future target
         └─ Stage 0 compiles Stage 1 → Rust

Stage 3: Full Self-Hosting              — 🎯 future target
         └─ Stage 2 compiles Stage 1 → identical output
```

For the current state of the toolchain, see the latest release notes (`releases/v0.8.3.md`) and the [DOL repository](https://github.com/univrs/dol).

---

## Links

- [DOL repository](https://github.com/univrs/dol)
- [Crates.io](https://crates.io/crates/dol)
- [VUDO Landing](https://vudo.univrs.io)

---

*"Systems designed to evolve and adapt to change."*

— The VUDO Team
