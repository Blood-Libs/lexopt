# Changelog

All notable changes to `lexopt` will be documented in this file.

## [v0.1.0] - 2026-12-31

### Added
- Pure Blood `v0.0.26` port of `lexopt 0.3.2` (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- Zero-allocation `Parser` over borrowed `[str]` slices (`from_iter`, `from_args`, `from_slice`) plus owned `OwnedParser` convenience (`Parser.from_vec`, `Parser.from_args_vec`).
- Zero-allocation `BytesParser` over flat packed `ArgvSlice` buffers (`LengthPrefixedU32`, `LengthPrefixedU16`, `NulDelimited`, `Spans`) and `BytesSliceParser` over borrowed `[[u8]]` slices, preserving arbitrary non-UTF-8 bytes verbatim in values while decoding ill-formed short flags via exact RFC 3629 maximal-subpart replacement (`U+FFFD`).
- Complete pedantic state machine: clustered short options (`-abc`), attached/separate values (`-oval`, `-o=val`, `-o val`, `--long=val`, `--long=`, `--long val`), dynamic `set_short_equals(bool)`, `--` end-of-options handling, standalone `-` positional handling, `UnexpectedValue` on unconsumed attached values, `MissingValue` with last-option tracking, lazy non-eager `values()`, `optional_value()`, `raw_args()`, `try_raw_args()`, `bin_name()`, and `state()` inspection.
- `ValueExt` typed value parsers (`parse_i64`, `parse_i32`, `parse_u64`, `parse_u32`, `parse_u16`, `parse_f64`, `parse_bool`, `parse_string`, `parse_with`, plus raw-byte `*_bytes` variants raising `Error.NonUnicodeValue` on invalid UTF-8).
- Exact `lexopt 0.3.2` human-readable diagnostics via zero-allocation `Error.format_into(mut out)` and `Error.format()`.
- Comprehensive verification suite: all upstream `lexopt 0.3.2` unit tests, RFC 3629 maximal-subpart & invalid UTF-8 tests, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz tests.
