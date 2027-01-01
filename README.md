# lexopt (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/lexopt/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/lexopt/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/lexopt@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/lexopt/](https://blood-libs.github.io/lexopt/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

> CI-verified on BIR VM + native LLVM x86_64. Benchmark vs Rust `1.101` queued for suite `v0.34.0`.
<!-- blood-libs:header:end -->

A minimalist, pedantic POSIX/GNU command-line argument parser written in 100% pure
Blood (`v0.0.26`), faithful to [`lexopt 0.3.2`](https://github.com/blyxxyz/lexopt)
with **zero heap allocations** (`@budget(max_heap_allocs: 0)`) across borrowed-slice
and flat-argv parsing.

- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), `wasm32-unknown-unknown` ready.
- **Zero-Allocation Hot Path:** `Parser` (`[str]`), `BytesParser` (flat packed
  `ArgvSlice`), and `BytesSliceParser` (`[[u8]]`) borrow directly from caller memory
  with zero heap allocations across `next()`, `value()`, `optional_value()`,
  `values()`, `raw_args()`, `try_raw_args()`, `bin_name()`, and `Error.format_into()`.
- **Pedantic `lexopt 0.3.2` Semantics:** clustered short flags (`-abc`), attached
  and separate values (`-ofile`, `-o=file`, `-o file`, `--long=value`, `--long=`),
  dynamic `set_short_equals(bool)`, `--` end-of-options separator, single `-` as
  positional argument, `UnexpectedValue` when an attached value is not consumed,
  lazy multi-value `values()`, safe lookahead via `try_raw_args()`, Unicode short
  flags (`-µ`, `-é`, `-💣`), and raw non-UTF-8 byte preservation in `BytesParser`.

## Installation

Add `lexopt` to your `package.blood`:

```blood
Package {
    name: "my_cli"
    version: "0.1.0"
    src: "."
    caps: []
    deps: [
        Dep { name: "lexopt", caps: [] }
    ]
}
```

## Quick Start

```blood
namespace my_cli

pub struct Config {
    pub thing: str,
    pub number: u32,
    pub shout: bool,
}

pub fn parse_args(argv: [str]) -> Config fails { lexopt.Error } {
    let thing: Option<str> = .None
    let number: u32 = 1u32
    let shout: bool = false
    let p: lexopt.Parser = lexopt.Parser.from_iter(argv)

    while true {
        let .Some(arg) = p.next()? else { break }
        match arg {
            lexopt.Arg.Short('n') | lexopt.Arg.Long("number") => {
                number = lexopt.parse_u32(p.value()?)?
            }
            lexopt.Arg.Long("shout") => {
                shout = true
            }
            lexopt.Arg.Value(val) if thing.is_none() => {
                thing = .Some(lexopt.parse_string(val))
            }
            _ => fail arg.unexpected(),
        }
    }

    let .Some(target) = thing else {
        fail lexopt.Error.from_str("missing argument THING")
    }
    Config { thing: target, number, shout }
}
```

## Flat Packed Argv (`ArgvSlice` + `BytesParser`)

For zero-allocation parsing over binary buffers, Linux `/proc/self/cmdline`
NUL-delimited buffers, or raw non-UTF-8 OS byte slices:

```blood
// Supports u32-prefixed, u16-prefixed, NUL-delimited, or explicit [ArgSpan] tables:
let argv: lexopt.ArgvSlice = lexopt.ArgvSlice.from_nul_delimited(cmdline_bytes)
let p: lexopt.BytesParser = lexopt.Parser.from_flat_argv(argv)
while true {
    let .Some(arg) = p.next()? else { break }
    match arg {
        lexopt.BytesArg.Short('o') => {
            let raw_path: [u8] = p.value()? // preserves invalid UTF-8 bytes verbatim
        }
        lexopt.BytesArg.Long(name) if lexopt.bytes_eq(name, "count") => {
            let count: u64 = lexopt.parse_u64_bytes(p.value()?)?
        }
        _ => fail arg.unexpected(),
    }
}
```

## Parity with `lexopt 0.3.2`

| Feature | `lexopt 0.3.2` (Rust) | `lexopt` (Blood) | Allocation Profile |
|---|---|---|---|
| `Parser.from_iter` / `from_args` / `from_slice` | `Parser::from_iter` / `from_args` | Full parity | **0 heap allocs** |
| `Parser.from_vec` / `from_args_vec` | Owned `Vec<OsString>` | `OwnedParser` | Caller-owned `Vec<str>` |
| Flat packed argv (`ArgvSlice`) & `[[u8]]` | N/A | `BytesParser` / `BytesSliceParser` | **0 heap allocs** |
| `next()`, `Arg::{Short, Long, Value}` | Full | Full (`Arg` + `BytesArg`) | **0 heap allocs** |
| `value()`, `optional_value()` | Full | Full | **0 heap allocs** |
| Lazy `values()` (`-a=b c` vs `-ab c`) | `ValuesIter` | `Values` / `BytesValues` | **0 heap allocs** |
| `raw_args()`, `try_raw_args()` | `RawArgs` (`peek`, `next_if`, `as_slice`) | `RawArgs` / `BytesRawArgs` | **0 heap allocs** |
| `bin_name()`, `set_short_equals(bool)` | Full | Full | **0 heap allocs** |
| `Parser.state()` inspection | Private | Public `ParserState` | **0 heap allocs** |
| `ValueExt` typed value parsers | `parse`, `parse_with`, `string` | `parse_{i64,i32,u64,u32,u16,f64,bool,string,with}` + `*_bytes` | **0 heap allocs** on success |
| `Error` diagnostics (`Display`) | Exact messages | `Error.format_into(mut out)` / `Error.format()` | **0 heap allocs** into pre-sized `Bytes` |
| Non-UTF-8 short/long/value bytes | Unix `OsString` | `BytesParser` / `BytesSliceParser` (RFC 3629 maximal subpart) | **0 heap allocs** on non-error paths |
| `Parser::from_env()` | Calls `std::env::args_os()` | Pass `std.os.args()` to `Parser.from_args(args.view_of())` | Keeps library `caps: []` |

## Testing & Verification

```sh
blood check
blood lint
blood test --engine vm
```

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

## License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
