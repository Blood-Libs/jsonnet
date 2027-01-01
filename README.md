# jsonnet

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/jsonnet/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/jsonnet/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/jsonnet@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/jsonnet/](https://blood-libs.github.io/jsonnet/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.317 ms | 0.969 ms | **Blood 3.05× faster** |
| WASM32 `Oz` gz | 256.4 KiB | 439.2 KiB | -42% |
| Native ELF / RSS | 1060.9 KiB / 4004 KiB | 2403.4 KiB / 4236 KiB | -56% ELF |
| LLVM Tests | 40/40 passed (2.39s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of the **Google Jsonnet** data templating language — complete lexer, recursive-descent/precedence-climbing parser, arena-indexed lazy evaluator with prototype object inheritance, virtual in-memory `import`/`importstr`/`importbin`, external variables (`extVar`/`extCode`), Top-Level Arguments (`tlaVar`/`tlaCode`), multi-format manifestors, and **151 `std.*` built-in functions** (plus `std.pi` and `std.thisFile`).

- **`caps: []`, `0 unsafe`, `0` external dependencies** — 100% pure Blood over `std`, compatible with native LLVM and freestanding `wasm32-unknown-unknown`.
- **True lazy evaluation with memoization** — object fields, `local` bindings (including mutual recursion), function arguments (unless `tailstrict`), and lazy `std` combinators (`makeArray`, `map`, `mapWithIndex`, `mapWithKey`, `get` default, `minArray`/`maxArray`/`avg` `onEmpty`, `trace` `rest`) evaluate strictly on demand and cache per instance.
- **Faithful Jsonnet prototype OOP** — late-bound `self`, `super.x`/`super[e]`/`e in super` and standalone `super`, outermost `$`, deep merge `+:`, field visibility (`:` default, `::` hidden, `:::` visible), object-level `local`s and deferred `assert`s, and OOP-preserving `std.objectRemoveKey`.
- **Arena-indexed VM heap & safety limits** — flat `Vec` arenas for AST nodes, thunks, lexical environments, arrays, and object layers, protected by `std.SecureMap` (SipHash), configurable `EvalLimits` (`max_parse_depth`, `max_stack`, `max_steps`, `max_string_bytes`, `max_collection_len`), cycle detection, and full evaluation stack traces.

## Installation

```sh
blood pkg add github:Blood-Libs/jsonnet@v0.2.0
```

## Quick Start

### Evaluate Jsonnet to JSON or a Typed `Value`

```blood
// Compact JSON
let compact: str = jsonnet.eval_to_json("""
    local base = {
        host: 'localhost',
        port: 8080,
        url: 'http://%(host)s:%(port)d' % self,
        secret:: error 'hidden fields are never manifested',
    };
    base { host: 'api.internal' }
""")?
assert compact == "{\"host\":\"api.internal\",\"port\":8080,\"url\":\"http://api.internal:8080\"}"

// Pretty JSON (2-space indent)
let pretty: str = jsonnet.eval_to_json_pretty("{ a: [1, 2], b: { ok: true } }", 2)?

// Materialized Value tree
let v: jsonnet.Value = jsonnet.eval("{ replicas: 3, kind: 'Deployment' }")?
assert v.get_view("kind") is .Some(.Str("Deployment"))
```

### Virtual In-Memory Imports, `extVar`, `tlaVar`, and Custom Limits

```blood
let vm: jsonnet.Vm = jsonnet.Vm.with_limits(jsonnet.EvalLimits {
    max_parse_depth: 128,
    max_stack: 256,
    max_steps: 2_000_000,
})
vm.add_file("lib/common.libsonnet", "{ tag(env):: 'svc-' + env }")
vm.add_ext_var("env", "prod")
vm.add_ext_code("replicas", "2 + 1")
vm.add_tla_var("region", "us-east-1")

let out: str = vm.eval_to_json("""
    local common = import 'lib/common.libsonnet';
    function(region) {
        name: common.tag(std.extVar('env')),
        replicas: std.extVar('replicas'),
        region: region,
    }
""")?
assert out == "{\"name\":\"svc-prod\",\"region\":\"us-east-1\",\"replicas\":3}"
```

## API Overview

| Entry Point | Purpose |
|---|---|
| `jsonnet.eval(src)` | Evaluate Jsonnet to a materialized `jsonnet.Value` |
| `jsonnet.eval_to_json(src)` | Evaluate and manifest to compact RFC 8259 JSON |
| `jsonnet.eval_to_json_pretty(src, indent)` | Evaluate and manifest to pretty-printed JSON |
| `jsonnet.Vm.new()` / `Vm.with_limits(limits)` | Create a reusable pure in-memory Jsonnet VM |
| `vm.add_file(path, content)` | Register a virtual file for `import` / `importstr` / `importbin` |
| `vm.add_ext_var(k, v)` / `vm.add_ext_code(k, expr)` | Bind external variables for `std.extVar(k)` |
| `vm.add_tla_var(k, v)` / `vm.add_tla_code(k, expr)` | Bind Top-Level Arguments for top-level functions |
| `vm.eval(src)` / `vm.eval_named(file, src)` | Evaluate with VM files/vars/TLAs to `Value` |
| `vm.eval_to_json(src)` / `vm.eval_to_json_pretty(src, n)` / `vm.eval_to_yaml(src)` | Evaluate and manifest directly to JSON or YAML |
| `jsonnet.parse(src)` / `jsonnet.lex(src, id, file)` | Standalone parser and lexer over `[u8]` |
| `err.format()` | Render `JsonnetError` with `file:line:col` and full stack trace |

## Parity & Coverage vs `CertainLach/jrsonnet`

| Area | Status | Details |
|---|---|---|
| **Lexing** | Full | `//`, `#`, `/* */` comments; `"..."`/`'...'` escapes + UTF-16 surrogates; verbatim `@"..."`/`@'...'`; `|||` & `|||-` text blocks with exact dedent & chomp; numbers & keywords |
| **Syntax & Precedence** | Full | All 19 binary ops, 4 unary ops, exact spec precedence, slices (`[a:b:c]`, `[::step]`), `obj { ... }` shorthand, `e in super`, `tailstrict`, methods, computed keys, nested array/object comprehensions |
| **Lazy Evaluation & OOP** | Full | Lazy thunks + memoization, mutual recursion (`local`), `self`/`super`/`$`, standalone `super`, deep merge `+:`, `:`, `::`, `:::`, object `local`s, deferred object `assert`s, OOP-safe `std.objectRemoveKey` |
| **Imports / ExtVars / TLAs** | Full (in-memory) | Virtual filesystem (`add_file`) with relative path resolution, `std.thisFile`, import caching, circular import detection, `import`, `importstr`, `importbin`, `extVar`/`extCode`, `tlaVar`/`tlaCode` |
| **Standard Library (`std.*`)** | 151 functions + `pi` + `thisFile` | Types/intro (17), Math (34), Strings/Formatting/Parsing/Encoding/Crypto (55: full `std.format`/`%`, UTF-8, Base64, MD5, SHA-1, SHA-256, SHA-512), Arrays & Sets with `keyF` (31), Objects + `prune` + RFC 7396 `mergePatch` (14), named-arg parity |
| **Manifest Formatters** | Full | `manifestJson`, `manifestJsonEx`, `manifestJsonMinified`, `manifestYamlDoc`, `manifestYamlStream`, `manifestIni`, `manifestToml`, `manifestTomlEx`, `manifestPython`, `manifestPythonVars`, `manifestXmlJsonml` |
| **Safety & Determinism** | Full | `caps: []`, `0 unsafe`, `std.SecureMap` SipHash, `max_parse_depth`, `max_stack`, `max_steps`, `max_string_bytes`, `max_collection_len` |
| **Known Phase-2 Omissions** | Documented | `std.parseYaml` (YAML parser), `std.native` host callback registry, `std.sha3`, experimental `jrsonnet` extensions (`??` null-coalesce, `exp-bigint`, `exp-regex`, `exp-preserve-order`), and host filesystem/CLI importer (intentional for `caps: []` purity) |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`1517995607221929416`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 49-jsonnet Benchmark Workload (Google Jsonnet Evaluation & Minified JSON Manifestation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.317 ms/call | 0.969 ms/call | **Blood 3.05× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 4004 KiB | 4236 KiB | -5% |
| **Native ELF binary** (stripped release) | 1060.9 KiB | 2403.4 KiB | -56% |
| **Release build time** (cold) | 8.4s | 30.7s | 3.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.521 ms/call | 1.431 ms/call | **Blood 2.74× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 955.5 KiB / **319.3 KiB** | 1835.5 KiB / 583.0 KiB | -45% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 649.1 KiB / **256.4 KiB** | 1115.3 KiB / 439.2 KiB | -42% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=40 executed=40 passed=40 failed=0 skipped=0 refused=0` (2.39s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.05× faster natively** (`0.317 ms` vs `0.969 ms`) and **Blood is 2.74× faster in WASM32** (-42% `Oz` gz), with `0 unsafe`, `caps: []`, -56% native ELF, and -5% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Independently implemented in pure Blood; language semantics, standard library specifications, and conformance scenarios studied from `CertainLach/jrsonnet` (`1b1f1f9a212868529fceb38f6f3786cb3543014b`, MIT) and the Google Jsonnet specification.
