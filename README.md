# ron

Pure Blood (`v0.0.26`) parser, AST, compact/pretty serializer, extensions engine, and JSON bridge for **RON (Rusty Object Notation)**, modeled on [`ron-rs/ron`](https://github.com/ron-rs/ron).

- **100% pure Blood:** `caps: []`, `deps: []`, `0 unsafe`, zero FFI — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Performance-first scanner & serializer:** single 256-byte ASCII LUT over `[u8]`, escape-free string fast path, O(n) range/float scanning, and pre-allocated `std.text.Builder`/`std.bytes.Bytes` output without intermediate AST clones.
- **Complete RON grammar:** `//` line comments, nested `/* /* ... */ */` block comments, `#![enable(...)]` extensions, decimal/`0x`/`0b`/`0o` integers with `i8..i128`/`u8..u128` suffixes and exact 128-bit `Int128`/`UInt128`, special floats (`inf`, `-inf`, `NaN`, `-NaN`, `-0.0`), escaped & raw strings (`r#"..."#`), byte strings (`b"..."`, `br#"..."#`), char/byte literals, raw & Unicode identifiers (`r#ident`), and all six numeric range shorthands (`a..b`, `a..=b`, `a..`, `..b`, `..=b`, `..`).
- **RON Extensions & Options:** full `Extensions` bitflags (`UNWRAP_NEWTYPES`, `IMPLICIT_SOME`, `UNWRAP_VARIANT_NEWTYPES`, `EXPLICIT_STRUCT_NAMES`) and `Options` (`default_extensions`, `recursion_limit` default `128`).
- **Rich Pretty-Printing:** `PrettyConfig` (`indentor`, `new_line`, `separator`, `depth_limit`, `separate_tuple_members`, `enumerate_arrays`, `extensions`, `struct_names`, `compact_arrays`, `compact_structs`, `compact_maps`, `escape_strings`, `compact_ranges`).
- **Bidirectional JSON <-> RON bridge:** convert directly between `ron.Value`, `std.json.Value`, and JSON/RON strings.

## Install

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ron/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ron/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ron@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/ron/](https://blood-libs.github.io/ron/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.582 ms | 1.156 ms | **Blood 1.99× faster** |
| WASM32 `Oz` gz | 57.3 KiB | 74.0 KiB | -23% |
| Native ELF / RSS | 362.0 KiB / 1900 KiB | 470.9 KiB / 2560 KiB | -23% ELF |
| LLVM Tests | 31/31 passed (1.09s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

## Quick Start

### Parse, navigate, and roundtrip RON

```blood
let src: str = """
/* Nested /* block */ comment */
GameConfig(
    window: (size: (1920, 1080), title: "Engine"),
    audio: Some(Volume(80)),
    scores: {"alice": 100, "bob": 200},
    range: 1..=10,
)
"""

let cfg: ron.Value = ron.from_str(src)?
assert cfg.struct_name() == .Some("GameConfig")
assert cfg.get_path("window.size.0") == .Some(ron.Value.uint(1920u64))
assert cfg.get_path("window.title") == .Some(ron.Value.str_val("Engine"))
assert cfg.get_path("scores.bob") == .Some(ron.Value.uint(200u64))
assert cfg.get_path("range.end") == .Some(ron.Value.uint(10u64))

// Compact serialization
let compact: str = ron.to_string(cfg)?
assert ron.from_str(compact)? == cfg
```

### Pretty formatting & `PrettyConfig`

```blood
let cfg_pretty: ron.PrettyConfig = ron.PrettyConfig.new()
    .with_indentor("  ")
    .with_compact_ranges(true)
    .with_enumerate_arrays(true)
    .with_separate_tuple_members(true)

let formatted: str = ron.to_string_pretty(cfg, cfg_pretty)?
assert ron.from_str(formatted)? == cfg
```

### Extensions & `Options`

```blood
let doc: ron.Document = ron.parse_document(
    "#![enable(implicit_some, unwrap_newtypes)]\nConfig(port: 8080, host: \"localhost\")"
)?
assert doc.declared_extensions.contains(ron.Extensions.implicit_some())
assert doc.declared_extensions.contains(ron.Extensions.unwrap_newtypes())

// Enforce explicit struct names & custom recursion limit
let strict: ron.Options = ron.Options.default()
    .with_default_extension(ron.Extensions.explicit_struct_names())
    .with_recursion_limit(64u64)

let parsed: ron.Value = strict.from_str("Point(x: 1.0, y: 2.0)")?

// Serialize with IMPLICIT_SOME (automatically preserves `Some(None)` ambiguity)
let pretty_is: ron.PrettyConfig = ron.PrettyConfig.new()
    .with_extensions(ron.Extensions.implicit_some())
assert ron.to_string_pretty(ron.Value.some(ron.Value.uint(5u64)), pretty_is)? == "#![enable(implicit_some)]\n5"
assert ron.to_string_pretty(ron.Value.some(ron.Value.none()), pretty_is)? == "#![enable(implicit_some)]\nSome(None)"
```

### Bidirectional JSON <-> RON bridge

```blood
let json_src: str = "{\"name\":\"Blood\",\"active\":true,\"tags\":[\"fast\",\"pure\"]}"
let ron_val: ron.Value = ron.from_json_string(json_src)?
let pretty_ron: str = ron.json_to_ron_pretty(json_src, ron.PrettyConfig.new())?
let json_back: str = ron.ron_to_json(pretty_ron)?
assert json_back == json_src
```

### Structured diagnostics with `Position` and `Span`

```blood
let err_text: str = try {
    let _ = ron.from_str("Struct(a: 1, a: 2)")?
    ""
} catch {
    e => e.display(),
}
// "1:14-1:15: Unexpected duplicate field named `a`"
```

## API Overview

| Module | Key Types & Functions |
|---|---|
| `value.blood` | `Value`, `Number`, `StructFields`, `VariantPayload`, `Document`, `Value.{field, at, map_get, map_get_str, get_path, as_str, as_bytes, as_option_view, as_option_with, unwrap_newtype_view}` |
| `int128.blood` | `Int128`, `UInt128`, `INT128_MIN`, `INT128_MAX`, `UINT128_MAX` |
| `extensions.blood` | `Extensions` (`UNWRAP_NEWTYPES`, `IMPLICIT_SOME`, `UNWRAP_VARIANT_NEWTYPES`, `EXPLICIT_STRUCT_NAMES`), `Options` (`default_extensions`, `recursion_limit`) |
| `error.blood` | `Position`, `Span`, `ErrorCode` (41 variants), `RonError` (`display`, `at`, `without_span`) |
| `lexer.blood` | 256-byte `RON_LUT`, UTF-8 scalar decoding, RON Unicode whitespace, Unicode XID & raw identifier classifiers, `is_unicode_debug_escaped` |
| `parser.blood` | `from_str`, `parse`, `from_str_with`, `from_bytes`, `from_bytes_with`, `parse_document`, `parse_document_with`, `parse_document_bytes_with`, `Options.{from_str, from_bytes, parse_document}` |
| `ser.blood` | `PrettyConfig`, `to_string`, `to_string_with`, `to_string_pretty`, `to_string_pretty_with`, `to_bytes_into`, `to_builder_into`, `Options.{to_string, to_string_pretty}` |
| `json.blood` | `to_json_value`, `from_json_value`, `to_json_string`, `to_json_string_pretty`, `from_json_string`, `ron_to_json`, `json_to_ron`, `json_to_ron_pretty` |

## Parity Matrix vs `ron-rs/ron` (`v0.12.3`)

| Feature Area | `ron-rs/ron` `v0.12.3` | `Blood-Libs/ron` `v0.1.0` | Notes |
|---|---|---|---|
| Line `//` & nested `/* /* */ */` comments | Yes | Yes | Full nesting depth tracking & unclosed-comment spans |
| `#![enable(...)]` + `#![type = ...]` / `#![schema = ...]` | Yes | Yes | `Document.declared_extensions` records enabled flags |
| `Extensions` (`UNWRAP_NEWTYPES`, `IMPLICIT_SOME`, `UNWRAP_VARIANT_NEWTYPES`, `EXPLICIT_STRUCT_NAMES`) | Yes | Yes | Enforced in parser, serializer, and `Value` extension views |
| Integers: dec/`0x`/`0b`/`0o`, `_`, `b'x'`, `i8..i128`/`u8..u128` suffixes | Yes (`integer128` feature) | Built-in | Exact `Int128`/`UInt128` + unsuffixed huge-decimal `f64` fallback |
| Floats: standard, exponents, `inf`/`-inf`/`NaN`/`-NaN`, `-0.0`, `f32`/`f64` | Yes | Yes | Shortest roundtrip serialization + IEEE `total_cmp`/`total_eq` |
| Strings (`\xNN` UTF-8, `\u{...}`, `\\\n`), `r#"..."#`, `b"..."`, `br#"..."#`, chars | Yes | Yes | Matches Rust `char::escape_debug` & raw string fallback |
| Raw (`r#ident`) & Unicode XID identifiers + `SuggestRawIdentifier` | Yes | Yes | Enforces keywords and duplicate struct fields |
| Numeric ranges (`0..5`, `1..=3`, `2..`, `..3`, `..=3`, `..`) | Yes | Yes | Parses to standard `Range*` structs; `compact_ranges` serialization |
| `PrettyConfig` (all formatting toggles + whitespace validation) | Yes | Yes | Includes `enumerate_arrays`, `depth_limit`, `compact_*`, `escape_strings` |
| Recursion limit protection (default `128`) | Yes | Yes | Enforced in both parser and serializer |
| Bidirectional JSON <-> RON bridge | Via `serde_json` | Built-in | Direct `std.json.Value` and string transcoding |
| `serde` typed `#[derive(Serialize, Deserialize)]` | Yes | Not in v0.1 | Uses dynamic `Value` AST + extension-aware view accessors |
| `PrettyConfig.path_meta` doc-comment injection | Yes | Not in v0.1 | Reserved for future schema/comment formatting work |

## Known Limitations

- **Dynamic AST (`Value`) rather than typed `serde` derive macros:** Blood `v0.0.26` does not ship Rust-style `serde` proc-macro traits; use `ron.Value` constructors and zero-copy `view` accessors (`field`, `at`, `get_path`, `as_option_with`, `unwrap_newtype_view`) to map RON documents to domain structs.
- **No `PrettyConfig.path_meta` comment emitter:** `PrettyConfig` covers all structural and escaping options of `ron-rs/ron` (`depth_limit`, `new_line`, `indentor`, `separator`, `struct_names`, `separate_tuple_members`, `enumerate_arrays`, `extensions`, `compact_arrays`, `compact_structs`, `compact_maps`, `escape_strings`, `compact_ranges`), excluding serde-path metadata comment injection.
- **Unit struct vs unit enum variant ambiguity in dynamic parsing:** Without a static target schema, bare `Foo` parses as `Value.EnumVariant("Foo", .Unit)` and `Foo()` parses as `Value.NamedStruct("Foo", .Tuple([]))`; both serialize identically to their RON syntax and roundtrip losslessly.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`6670928305980004118`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 31-ron Benchmark Workload (RON Parse + Canonical AST Walk + Compact Roundtrip)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.582 ms/call | 1.156 ms/call | **Blood 1.99× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2560 KiB | -26% |
| **Native ELF binary** (stripped release) | 362.0 KiB | 470.9 KiB | -23% |
| **Release build time** (cold) | 3.0s | 6.3s | 2.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.046 ms/call | 2.039 ms/call | **Blood 1.95× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 211.7 KiB / **73.9 KiB** | 208.2 KiB / 79.0 KiB | -6% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 111.7 KiB / **57.3 KiB** | 166.9 KiB / 74.0 KiB | -23% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=31 executed=31 passed=31 failed=0 skipped=0 refused=0` (1.09s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.99× faster natively** (`0.582 ms` vs `1.156 ms`) and **Blood is 1.95× faster in WASM32** (-23% `Oz` gz), with `0 unsafe`, `caps: []`, -23% native ELF, and -26% Peak RSS.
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

## License & Attribution

Licensed under the Apache License, Version 2.0 ([`LICENSE`](./LICENSE)). See [`NOTICE.md`](./NOTICE.md) for upstream `ron-rs/ron` attribution.
