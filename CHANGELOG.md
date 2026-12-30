# Changelog

All notable changes to `jsonnet` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Complete pure Blood `v0.0.26` Google Jsonnet implementation (`caps: []`, `0 unsafe`, `0` external dependencies, native + `wasm32-unknown-unknown` compatible).
- Full byte-slice lexer (`lexer.blood`) supporting `//`, `#`, and `/* ... */` comments, single/double-quoted strings with Unicode UTF-16 surrogate pairs, verbatim strings (`@"..."`, `@'...'`), and `|||` / `|||-` text blocks with exact dedent and chomp rules.
- Full recursive-descent + precedence-climbing parser (`parser.blood`, `ast.blood`) covering exact Jsonnet operator precedence, slices (`[::step]`), `obj { ... }` shorthand, methods, computed keys, nested array/object comprehensions, and `max_parse_depth` guard.
- Arena-indexed lazy evaluator (`eval.blood`, `object.blood`, `value.blood`) with memoized thunks, mutual recursion in `local`, prototype inheritance (`self`, `super`, standalone `super`, `$`, `+:`, `:`, `::`, `:::`), deferred object assertions, OOP-preserving `std.objectRemoveKey`, in-memory `import`/`importstr`/`importbin` with relative resolution and cycle detection, `extVar`/`extCode`, `tlaVar`/`tlaCode`, and configurable `EvalLimits` with full stack traces (`error.blood`).
- Complete `std.format` / `%` formatter (`format.blood`) and multi-format manifestors (`manifest.blood`: JSON, YAML doc & stream, INI, TOML, Python, XML JsonML, and string escapers).
- 151 `std.*` built-in functions + `std.pi` + `std.thisFile` (`stdlib.blood`) with official parameter names for named-argument calls, stable `keyF` sorting/sets, RFC 7396 `mergePatch`, `prune`, `parseJson`, UTF-8/Base64, and MD5/SHA-1/SHA-256/SHA-512 via `std.crypto`.
- Comprehensive test suite (`lexer_parser_tests.blood`, `eval_oop_tests.blood`, `stdlib_tests.blood`, `upstream_conformance_tests.blood`) porting upstream `jrsonnet` conformance cases plus `std.Tape` property tests.
