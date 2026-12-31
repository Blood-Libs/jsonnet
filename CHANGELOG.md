# Changelog

All notable changes to `jsonnet` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Zero-alloc small-scope `FastEnv` arena (`eval.blood`)**: inline 4-slot lexical frames with O(1) `shadows_std` tracking eliminate `SecureMap` allocation and SipHash overhead across `local` bindings, comprehensions, object locals, and closure calls while keeping 100% `v0.1.0` `Vm`/`EnvData` API compatibility.
- **Flat small-layer & small-cache tables (`eval.blood`, `object.blood`, `stdlib.blood`)**: layers and per-object field caches with `<= 16` entries use flat `Vec` side-tables (spilling transparently to `SecureMap` above 16), eliminating SipHash and duplicate key clones across object literals, comprehensions, `std.mergePatch`, `std.prune`, `std.mapWithKey`, and `std.objectKeysValues`.
- **Lazy stack-frame materialization (`RawFrame`)**: `obj_get_field` and closure calls record compact `Span` frames and resolve `line:col` lazily only in `Vm.make_error`, removing O(N) source scans on every field evaluation.
- **Direct `std.*` builtin dispatch & zero-Vec arity paths (`eval.blood`, `stdlib.blood`)**: `try_direct_std_builtin`, `builtin_arity`, `call_func_1`/`call_func_2`, and `call_builtin_1`/`call_builtin_2` bypass `std` object lookup, `builtin_param_names` `Vec<str>` allocation, and argument `Vec` allocation; eliminated `vm.arrays[aid].clone()` across all stdlib array/set/join/fold operations and added in-place insertion sort (`<= 16`) in `merge_sort_keyed` and `sort_field_names`.
- **Dedicated stack-sorted minified JSON emitter (`manifest.blood`, `eval.blood`, `value.blood`, `format.blood`)**: single-layer small objects sort visible field indices on the stack and emit literal fields directly without `Vec<str>` allocations or intermediate `Val`/string clones; added fast integer formatting (`push_i64_decimal`), single-pass unescaped JSON string emission, and stack-buffered `%s`/`%d` formatting.
- **Zero-clone lexer & parser fast paths (`lexer.blood`, `parser.blood`)**: tight whitespace loop, `match`-dispatched punctuation, zero-`Bytes` unescaped string lexing, fast `u64` integer accumulation, `take_tok_text` move extraction in parser, and removal of redundant `src`/`file` clones on `Parser`.
- **Measured benchmark improvement (`_bench/49-jsonnet/fixture.bin`, bit-exact FNV-1a `1517995607221929416`)**: VM BIR steps `30,577,705` -> `4,898,809` (`6.24x` speedup), heap allocations `~8,343` -> `~2,406` (`3.47x` fewer), buffer copies `~2,179` -> `~706` (`3.09x` fewer).

## [0.1.0] - 2026-12-30

### Added
- Complete pure Blood `v0.0.26` Google Jsonnet implementation (`caps: []`, `0 unsafe`, `0` external dependencies, native + `wasm32-unknown-unknown` compatible).
- Full byte-slice lexer (`lexer.blood`) supporting `//`, `#`, and `/* ... */` comments, single/double-quoted strings with Unicode UTF-16 surrogate pairs, verbatim strings (`@"..."`, `@'...'`), and `|||` / `|||-` text blocks with exact dedent and chomp rules.
- Full recursive-descent + precedence-climbing parser (`parser.blood`, `ast.blood`) covering exact Jsonnet operator precedence, slices (`[::step]`), `obj { ... }` shorthand, methods, computed keys, nested array/object comprehensions, and `max_parse_depth` guard.
- Arena-indexed lazy evaluator (`eval.blood`, `object.blood`, `value.blood`) with memoized thunks, mutual recursion in `local`, prototype inheritance (`self`, `super`, standalone `super`, `$`, `+:`, `:`, `::`, `:::`), deferred object assertions, OOP-preserving `std.objectRemoveKey`, in-memory `import`/`importstr`/`importbin` with relative resolution and cycle detection, `extVar`/`extCode`, `tlaVar`/`tlaCode`, and configurable `EvalLimits` with full stack traces (`error.blood`).
- Complete `std.format` / `%` formatter (`format.blood`) and multi-format manifestors (`manifest.blood`: JSON, YAML doc & stream, INI, TOML, Python, XML JsonML, and string escapers).
- 151 `std.*` built-in functions + `std.pi` + `std.thisFile` (`stdlib.blood`) with official parameter names for named-argument calls, stable `keyF` sorting/sets, RFC 7396 `mergePatch`, `prune`, `parseJson`, UTF-8/Base64, and MD5/SHA-1/SHA-256/SHA-512 via `std.crypto`.
- Comprehensive test suite (`lexer_parser_tests.blood`, `eval_oop_tests.blood`, `stdlib_tests.blood`, `upstream_conformance_tests.blood`) porting upstream `jrsonnet` conformance cases plus `std.Tape` property tests.
