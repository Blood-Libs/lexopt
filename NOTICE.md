# NOTICE

`lexopt` (`Blood-Libs/lexopt`) is an independent, clean-room pure Blood
implementation of a minimalist pedantic POSIX/GNU command-line argument parser.

## Upstream Reference Studied

- **Project:** `blyxxyz/lexopt` — crate `lexopt` `0.3.2` (18.2M+ downloads on crates.io)
  - **Repository:** <https://github.com/blyxxyz/lexopt>
  - **Crates.io `lexopt 0.3.2` VCS SHA (`.cargo_vcs_info.json`):** `f52c6a620b59dcadb01701c039cd4b270e2d5966`
  - **Original Author / Copyright:** Jan Verbeek (`jan.verbeek@posteo.nl`)
  - **Original License:** MIT License

## Algorithms & Semantics Implemented

- **UTF-8 Maximal-Subpart Decoder & Lossy Formatting (`utf8.blood`):**
  - Exact RFC 3629 / Rust `Utf8Error::error_len()` maximal ill-formed subpart stepping (`first_codepoint`), `push_utf8_lossy`, `bytes_eq_lossy`, and Unix-style Debug quoting (`push_debug_bytes`, `push_debug_str`).
- **Pedantic State Machine (`parser.blood`, `bytes_parser.blood`, `slice_bytes_parser.blood`):**
  - `Parser` over borrowed `[str]` slices (plus `OwnedParser` via `Parser.from_vec` / `Parser.from_args_vec`), `BytesParser` over zero-allocation flat packed `ArgvSlice` buffers (`LengthPrefixedU32`, `LengthPrefixedU16`, `NulDelimited`, `Spans`), and `BytesSliceParser` over borrowed `[[u8]]` slices.
  - Full `lexopt 0.3.2` semantics: clustered short flags (`-abc`), attached and separate short values (`-ofile`, `-o=file`, `-o file`), `set_short_equals(bool)` dynamic toggling, `--long=value` / `--long=` / `--long value`, `--` end-of-options handling, standalone `-` as positional value, `UnexpectedValue` on unconsumed attached values, `MissingValue` tracking the last emitted option, lazy non-eager `values()`, `optional_value()`, `raw_args()`, `try_raw_args()`, `bin_name()`, Unicode short options, and non-UTF-8 raw byte preservation.
- **Typed Value Parsers (`value_ext.blood`) & Diagnostics (`types.blood`):**
  - `ValueExt` (`parse_i64`, `parse_i32`, `parse_u64`, `parse_u32`, `parse_u16`, `parse_f64`, `parse_bool`, `parse_string`, `parse_with`, plus raw `[u8]` variants raising `NonUnicodeValue` on invalid UTF-8).
  - Exact `lexopt 0.3.2` human-readable diagnostics via `Error.format_into(mut out)` (zero-allocation into pre-reserved `std.bytes.Bytes`) and `Error.format()`.

This repository contains no code copied verbatim from upstream Rust sources; all
Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
