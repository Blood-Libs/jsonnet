# Third-Party Notices and Attribution

This package (`jsonnet`) is an independent, clean-room implementation of the Google Jsonnet
data templating language written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero
external dependencies, zero host I/O, native LLVM and freestanding `wasm32-unknown-unknown`
compatible).

## Upstream Reference Studied

- **Project:** `jrsonnet` (`CertainLach/jrsonnet`)
- **Repository:** <https://github.com/CertainLach/jrsonnet>
- **Commit studied:** `1b1f1f9a212868529fceb38f6f3786cb3543014b`
- **Original License:** MIT License
- **Original Author:** Yaroslav Bolyukin (`CertainLach`) and contributors

The Jsonnet lexical grammar (including `|||` / `|||-` text blocks), operator precedence,
lazy thunk semantics, prototype object inheritance (`self`, `super`, `$`, `+:`, `:`, `::`, `:::`,
object assertions, and `objectRemoveKey`), standard library parameter names and behaviors,
manifest formatters (JSON, YAML, INI, TOML, Python, XML JsonML), and conformance test scenarios
were studied from `CertainLach/jrsonnet` and re-implemented idiomatically in pure Blood using
arena-indexed thunks, environments, and object layers.

## Language Specification Reference

- **Language:** Google Jsonnet (<https://jsonnet.org/>)
- **Specification:** <https://jsonnet.org/ref/spec.html>
- **Original Authors:** Google Inc. and Jsonnet contributors (Apache-2.0 License)
