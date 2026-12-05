# Awesome CleverLang [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of packages, tools, projects, agent skills, and learning resources for [CleverLang](https://cleverlang.org/) — a fast systems programming language with built-in formal verification, capability-based security, and constant-time secret types.

## Contents

- [Official](#official)
- [Community Projects](#community-projects)
- [AI Agent Skills](#ai-agent-skills)
- [Packages](#packages)
  - [Cryptography & Security](#cryptography--security)
  - [Parsing & Compression](#parsing--compression)
  - [Terminal UI & Tooling](#terminal-ui--tooling)
- [Editor Support & Tooling](#editor-support--tooling)
- [Learning & Documentation](#learning--documentation)
- [Articles](#articles)
- [Contributing](#contributing)

## Official

- [cleverlang](https://github.com/cleverlang/cleverlang) - Official compiler, standard library, verifier (`clever prove`), trust auditor (`clever trust`), mutation tester, simulator, and CLI toolchain.
- [cleverc](https://github.com/cleverlang/cleverc) - Pure-CleverLang self-hosting compiler targeting C and WebAssembly.
- [cleverlang.org](https://cleverlang.org/) - Official website, documentation hub, and release notes.
- [CleverLang Playground](https://cleverlang.org/lab.html#playground) - Run and verify CleverLang code directly in the browser via `cleverc.wasm`.
- [pkg.cleverlang.org](https://pkg.cleverlang.org/) - Official package registry where every published version is compiled and capability-audited at the edge by `cleverc.wasm`. ([Publishing docs](https://pkg.cleverlang.org/docs))

## Community Projects

- [cleverfetch](https://trylle.com/xlab/cleverfetch) - Fast, formally verified, fastfetch-inspired system information CLI written in CleverLang with Linux Landlock and seccomp sandboxing.

## AI Agent Skills

- [cleverlang-skill](https://github.com/xlab/cleverlang-skill) - Agent Skill (`npx skills add xlab/cleverlang-skill`) for developing, formally verifying, sandboxing, benchmarking, and distributing native CLI apps and libraries in CleverLang.

## Packages

Packages published on [pkg.cleverlang.org](https://pkg.cleverlang.org/) have their capabilities, `unsafe` blocks, `extern` calls, and verified laws computed automatically at publish time and pinned by content hash.

### Cryptography & Security

- [crypto](https://pkg.cleverlang.org/pkg/crypto) - Cryptography library with hashes, AEADs, curves, and signatures, constant-time on `Secret<T>` data (`caps = []`, `0` unsafe, `64` laws).
- [pq](https://pkg.cleverlang.org/pkg/pq) - Post-quantum ML-KEM (FIPS 203) key exchange and ML-DSA (FIPS 204) signatures with constant-time `Secret<T>` handling (`caps = []`, `0` unsafe, `12` laws).
- [tls13](https://pkg.cleverlang.org/pkg/tls13) - TLS 1.3 implementation with hybrid post-quantum key exchange (`X25519MLKEM768`) (`caps = []`, `0` unsafe, `21` laws).

### Parsing & Compression

- [gzip](https://pkg.cleverlang.org/pkg/gzip) - RFC 1952 gzip decoder in pure CleverLang with strict header, CRC-32, and size checks (`caps = []`, `0` unsafe, `13` laws).
- [json](https://pkg.cleverlang.org/pkg/json) - SIMD JSON validator, minifier, parser, serializer, and JSON Pointer queries (`caps = []`, `0` unsafe, `21` laws).
- [tar](https://pkg.cleverlang.org/pkg/tar) - PAX, USTAR, GNU, and V7 tar reader, validator, and writer with strict path confinement, zero allocation, and `@noabort(strict)` (`caps = []`, `0` unsafe, `15` laws).

### Terminal UI & Tooling

- [install](https://pkg.cleverlang.org/pkg/install) - `clever-install`, the sandboxed CleverLang toolchain installer confined to `~/.clever` with a `tui` progress view (`0` unsafe).
- [tui](https://pkg.cleverlang.org/pkg/tui) - Immediate-mode terminal UI library with layout, styled cells, diff renderer, input parsing, and widgets including gauges, sparklines, tables, lists, tabs, and charts (`caps = []`, `0` unsafe, `16` laws).

## Editor Support & Tooling

- [VS Code Extension](https://github.com/cleverlang/cleverlang/tree/main/editors/vscode) - Official Visual Studio Code extension with syntax highlighting and `clever lsp` integration.
- [Language Server (`clever lsp`)](https://github.com/cleverlang/cleverlang) - Built-in Language Server Protocol server over stdio for diagnostics, completion, and editor integration.
- [FFI & Binding Generators](https://cleverlang.org/blog/calling-cleverlang-from-rust-c-python.html) - Built-in `clever header` (C/C++), `clever rust` (Rust `cc` crate), `clever js` (typed JS/Wasm), and Python `ctypes` interop.

## Learning & Documentation

- [The CleverLang Book](https://cleverlang.org/book/) - Complete guide to the language:
  - [01 — Quickstart](https://cleverlang.org/book/01-quickstart.html)
  - [02 — Language Tour](https://cleverlang.org/book/02-language-tour.html)
  - [03 — Second-Class Borrows](https://cleverlang.org/book/03-second-class-borrows.html)
  - [04 — Proving and Trust](https://cleverlang.org/book/04-proving-and-trust.html)
  - [05 — Capabilities, Concurrency, and GPU](https://cleverlang.org/book/05-capabilities-concurrency-gpu.html)
  - [06 — Constant-Time Crypto](https://cleverlang.org/book/06-constant-time-crypto.html)
  - [07 — Coming from Rust, Kotlin, and Lean](https://cleverlang.org/book/07-coming-from-rust-kotlin-lean.html)
  - [08 — v0.1 Reference](https://cleverlang.org/book/08-v01-reference.html)
- [Language Tour](https://cleverlang.org/tour.html) - Interactive walkthrough of CleverLang syntax, proofs, and capabilities.
- [Proofs](https://cleverlang.org/proofs/) - How `requires`, `ensures`, `law`, and SMT/Lean verification work in practice.
- [Constant-Time Secrets](https://cleverlang.org/secrets/) - How `Secret<T>` prevents secret-dependent branches and memory accesses at compile time.
- [Package Capabilities & Lockfile](https://cleverlang.org/packages/) - How compiler-enforced capability budgets and content-addressed lockfiles secure dependencies.
- [Verification Ledger](https://cleverlang.org/verification.html) - Public record of verified properties and test counts across the toolchain.
- [Benchmarks](https://cleverlang.org/benchmarks.html) - Reproducible Wave 1 benchmark methodology and results.
- [Language Comparison](https://cleverlang.org/compare/) - Side-by-side comparison with Rust, Zig, C, and Lean.
- [Release Waves](https://cleverlang.org/waves/) - Roadmap of public release waves.
- [FAQ](https://cleverlang.org/faq/) - Frequently asked questions about CleverLang.

## Articles

- [Why CleverLang exists](https://cleverlang.org/blog/why-cleverlang.html) - Design motivation behind combining native speed with built-in proofs and capability security.
- [What a dependency is allowed to do](https://cleverlang.org/blog/packages.html) - How CleverLang's package manager computes and enforces dependency capabilities.
- [A tour of the standard library](https://cleverlang.org/blog/standard-library.html) - Overview of modules included in the CleverLang standard library.
- [Calling CleverLang from Rust, C, Python and JavaScript](https://cleverlang.org/blog/calling-cleverlang-from-rust-c-python.html) - Embedding compiled CleverLang libraries across ecosystems.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for details.
