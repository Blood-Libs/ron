# Changelog

All notable changes to `Blood-Libs/ron` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood (`v0.0.26`) RON (Rusty Object Notation) implementation with `caps: []`, `deps: []`, `0 unsafe`, compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`.
- Byte-oriented lexer (`lexer.blood`) with a single 256-byte ASCII LUT, Unicode whitespace/XID identifier classification, raw identifier validation (`r#ident`), and bounded linear `..` range scanning.
- Recursive-descent parser (`parser.blood`) supporting:
  - Line comments (`//`) and arbitrarily nested block comments (`/* /* ... */ */`).
  - Document extension attributes (`#![enable(...)]`) plus ignored `#![type = "..."]` and `#![schema = "..."]` attributes.
  - All RON integer formats (decimal, `0x`, `0b`, `0o`, `_` separators, byte literals `b'x'`, explicit `i8..i128`/`u8..u128` suffixes with bounds checking, exact 128-bit `Int128`/`UInt128` arithmetic, and unsuffixed huge-decimal float fallback).
  - Standard and special floats (`inf`, `-inf`, `NaN`, `-NaN`, `f32`/`f64` suffixes, `_` placement validation).
  - Escaped strings (`\xNN` including multi-byte UTF-8, `\u{...}`, `\\\n`/`\\\r\n` continuations), raw strings (`r#"..."#`), byte strings (`b"..."`), raw byte strings (`br#"..."#`), and char literals.
  - All six numeric range shorthands (`a..b`, `a..=b`, `a..`, `..b`, `..=b`, `..`).
  - Unit, tuples, sequences, maps, anonymous structs, named structs (unit, tuple, named fields), `Option` (`Some`/`None`), enum variants, duplicate field detection, `SuggestRawIdentifier`, and configurable recursion limit (default `128`).
- Full `Extensions` bitflags (`UNWRAP_NEWTYPES`, `IMPLICIT_SOME`, `UNWRAP_VARIANT_NEWTYPES`, `EXPLICIT_STRUCT_NAMES`) and `Options` builder (`default_extensions`, `recursion_limit`).
- Structured diagnostics (`Position { line, col, byte_offset }`, `Span`, 41-variant `ErrorCode`, `RonError.display()`).
- Compact (`to_string`, `to_string_with`, `to_bytes_into`) and pretty (`to_string_pretty`, `to_string_pretty_with`, `to_builder_into`) serializers with full `PrettyConfig` (`depth_limit`, `new_line`, `indentor`, `separator`, `struct_names`, `separate_tuple_members`, `enumerate_arrays`, `extensions`, `compact_arrays`, `compact_structs`, `compact_maps`, `escape_strings`, `compact_ranges`), Rust `char::escape_debug` string escaping, raw string/byte-string fallback, and `IMPLICIT_SOME` backtracking.
- Bidirectional JSON <-> RON bridge (`to_json_value`, `from_json_value`, `to_json_string`, `to_json_string_pretty`, `from_json_string`, `ron_to_json`, `json_to_ron`, `json_to_ron_pretty`).
- Ergonomic `Value` navigation helpers (`field`, `at`, `map_get`, `map_get_str`, `get_path`, `as_str`, `as_bytes`, `as_option_view`, `as_option_with`, `unwrap_newtype_view`).
- Comprehensive test suite porting key upstream `ron-rs/ron` test vectors plus `std.Tape` property-based roundtrip and arbitrary-bytes fuzz tests.
