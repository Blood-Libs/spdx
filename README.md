# spdx

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/spdx/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/spdx/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/spdx@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/spdx/](https://blood-libs.github.io/spdx/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.130 ms | 0.169 ms | **Blood 1.29× faster** |
| WASM32 `Oz` gz | 28.5 KiB | 40.0 KiB | -29% |
| Native ELF / RSS | 219.0 KiB / 1688 KiB | 447.1 KiB / 2272 KiB | -51% ELF |
| LLVM Tests | 45/45 passed (0.77s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` **SPDX License List (v3.29.0)** database, **SPDX Annex IV License Expression** lexer/parser, canonicalizer, and policy compliance evaluator, modeled after [`EmbarkStudios/spdx`](https://github.com/EmbarkStudios/spdx).

- **`caps: []` and `0 unsafe`** — 100% pure, zero host capabilities, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible.
- **Complete SPDX License List v3.29.0** — all **747 licenses** (including `NOASSERTION`), **86 exceptions**, and **33 legacy imprecise aliases** embedded in cache-friendly Struct-of-Arrays `const` tables (`LICENSE_NAMES`, `LICENSE_FULL_NAMES`, `LICENSE_FLAGS`, `LICENSE_CI_ORDER`, `EXCEPTION_NAMES`, `EXCEPTION_FLAGS`, `EXCEPTION_CI_ORDER`).
- **Compact `Copy` identifiers** — `LicenseId` and `ExceptionId` pack into a single `u16` index (2 bytes) with `Eq`, `Ord`, `Hash`, `Show`, and O(1) flag checks (`IS_OSI_APPROVED`, `IS_FSF_LIBRE`, `IS_DEPRECATED`, `IS_COPYLEFT`, `IS_GNU`).
- **Zero-allocation hot paths** — O(log n) exact and case-insensitive binary searches (`license_id`, `license_id_ignore_case`, `exception_id`, `exception_id_ignore_case`), `gnu_license_id`, `imprecise_license_id`, `LicenseReq.matches`, `Licensee.satisfies`, and fixed-stack RPN `Expression.evaluate` are all verified under `@budget(max_heap_allocs: 0)`.
- **Linear RPN engine** — shunting-yard parser compiles expressions into a flat `Vec<ExprNode>` (no recursive AST pointers), supporting strict/lax modes, minimal-parentheses canonicalization, failure attribution, and priority-preserving requirement minimization for SBOM / policy tooling.

## Installation

```sh
blood pkg add github:Blood-Libs/spdx@v0.1.0
```

## Quick Start

### 1. License & Exception Lookups (O(log n), 0 heap allocs)

```blood
let .Some(bsd) = spdx.license_id("BSD-3-Clause") else { return }
assert bsd.is_osi_approved() && bsd.is_fsf_libre() && !bsd.is_copyleft() && !bsd.is_deprecated()
assert bsd.full_name() == "BSD 3-Clause \"New\" or \"Revised\" License"
assert bsd.version() == .Some("3")
assert bsd.base() == "BSD"

// Case-insensitive O(log n) lookup (0 heap allocations)
assert spdx.license_id_ignore_case("apache-2.0") == spdx.license_id("Apache-2.0")
assert spdx.exception_id_ignore_case("llvm-exception") == spdx.exception_id("LLVM-exception")

// GNU helper & legacy imprecise aliases
assert spdx.gnu_license_id("GPL-2.0", true) == spdx.license_id("GPL-2.0-or-later")
let .Some(hit) = spdx.imprecise_license_id("simplified bsd license") else { return }
let (bsd2_id, matched_len) = hit
assert spdx.license_id("BSD-2-Clause") == .Some(bsd2_id) && matched_len == 22u64
```

### 2. Parsing, Precedence & Canonicalization

```blood
// Strict SPDX 2.3/3.0 parsing (precedence: + > WITH > AND > OR)
let expr: spdx.Expression = spdx.Expression.parse("(Apache-2.0 WITH LLVM-exception OR Apache-2.0) AND MIT")?
assert expr.canonical() == "(Apache-2.0 WITH LLVM-exception OR Apache-2.0) AND MIT"

// Strip redundant parentheses automatically
let noisy: spdx.Expression = spdx.Expression.parse("((((MIT OR (Apache-2.0)))))")?
assert noisy.canonical() == "MIT OR Apache-2.0"
assert noisy == spdx.Expression.parse("MIT OR Apache-2.0")?

// Lax parsing & canonicalization for legacy ecosystem strings
let fixed: Option<str> = spdx.Expression.canonicalize("apache with LLVM-exception/gpl-3.0+ and gplv2")?
assert fixed == .Some("Apache-2.0 WITH LLVM-exception OR GPL-3.0-or-later AND GPL-2.0-only")

let lax_expr: spdx.Expression = spdx.Expression.parse_mode("MIT/Apache-2.0+", spdx.ParseMode.lax())?
```

### 3. Policy Evaluation, Failure Attribution & Minimization

```blood
let expr: spdx.Expression = spdx.Expression.parse("ISC AND OpenSSL AND (MIT OR Apache-2.0)")?

// Built-in OSI / FSF / Copyleft boolean evaluation (0 heap allocations)
assert expr.is_osi_approved()
assert !expr.is_copyleft()
assert spdx.Expression.parse("MIT AND GPL-3.0-only")?.is_copyleft()
assert !spdx.Expression.parse("MIT OR GPL-3.0-only")?.is_copyleft()

// Custom policy predicate with exact failure reporting
let res: Result<(), Vec<spdx.LicenseReq>> = expr.evaluate_with_failures { req =>
    match req.license.id() {
        .Some(id) => id.name() == "MIT" || id.name() == "ISC",
        .None => false,
    }
}
// res is .Err([OpenSSL, Apache-2.0])

// Priority-preserving minimal accepted set (for SBOM / license auditing)
let accepted: Vec<spdx.Licensee> = [
    spdx.Licensee.parse("Apache-2.0")?,
    spdx.Licensee.parse("ISC")?,
    spdx.Licensee.parse("OpenSSL")?,
    spdx.Licensee.parse("MIT")?,
]
let minimal: Vec<spdx.LicenseReq> = expr.minimized_requirements(accepted.view_of())?
// Minimal set chooses Apache-2.0 (higher priority than MIT) + ISC + OpenSSL
```

### 4. Version-Compatible Requirement Matching (`LicenseReq.matches`)

```blood
let .Some(gpl2_later) = spdx.license_id("GPL-2.0-or-later") else { return }
let .Some(gpl3_only) = spdx.license_id("GPL-3.0-only") else { return }
let .Some(gpl3_later) = spdx.license_id("GPL-3.0-or-later") else { return }

let req = spdx.LicenseReq.from_id(gpl2_later)
assert req.matches(spdx.LicenseReq.from_id(gpl3_only))
assert req.matches(spdx.LicenseReq.from_id(gpl3_later))
```

### 5. Rich Caret Diagnostics (`ParseError`)

```blood
let err_res: Result<spdx.Expression, spdx.ParseError> = try spdx.Expression.parse("MIT OR NOPE")
if err_res is .Err(e) {
    // MIT OR NOPE
    //        ^^^^ unknown term
    let msg: str = e.format()
    let (start, end) = e.span_tuple()
    assert start == 7u64 && end == 11u64
}
```

## Architecture & Module Layout

| File | Responsibility |
|---|---|
| `error.blood` | `Span`, `ParseError`, `ParseErrorReason`, `MinimizeError`, caret `format()` |
| `identifiers.blood` | SPDX v3.29.0 747-license SoA `const` tables, flags, `LicenseId`, exact + CI binary search, `gnu_license_id`, `imprecise_license_id` |
| `exceptions.blood` | SPDX v3.29.0 86-exception SoA `const` tables, `ExceptionId`, exact + CI binary search |
| `types.blood` | `LicenseRef`, `LicenseItem`, `AdditionRef`, `AdditionItem`, `LicenseReq` (`matches`), `Licensee` (`parse`, `satisfies`) |
| `lexer.blood` | `ParseMode` (`STRICT`, `LAX`, granular flags), `Token`, `LexerToken`, `Lexer` with strict Annex IV ref validation & Unicode whitespace |
| `expression.blood` | `Operator`, `ExpressionReq`, `ExprNode`, shunting-yard parser to linear RPN `Expression`, `canonical()`, `canonicalize()` |
| `eval.blood` | Fixed-stack 0-alloc `evaluate` (with >64 depth heap fallback), `evaluate_with_failures`, `is_osi_approved`, `is_fsf_libre`, `is_copyleft`, `satisfies` |
| `minimize.blood` | Priority-preserving minimal license requirement solver (`minimized_requirements`) |

## Parity vs Upstream (`EmbarkStudios/spdx` v0.13.8)

| Feature | `EmbarkStudios/spdx` | Blood `spdx` v0.1.0 | Notes |
|---|---|---|---|
| SPDX License List v3.29.0 (747 licenses + `NOASSERTION`) | Yes | Yes | 1-to-1 flags (`OSI`, `FSF`, `DEPRECATED`, `COPYLEFT`, `GNU`) |
| SPDX Exception List v3.29.0 (86 exceptions) | Yes | Yes | Exact + O(log n) case-insensitive lookup |
| `license_id`, `exception_id`, `gnu_license_id`, `imprecise_license_id` | Yes | Yes | All verified `@budget(max_heap_allocs: 0)` |
| Case-insensitive O(log n) `license_id_ignore_case` / `exception_id_ignore_case` | No | Yes | Dedicated `u16` sorted CI index tables |
| Annex IV Lexer (`+`, `WITH`, `AND`, `OR`, parens, `LicenseRef`, `AdditionRef`, `DocumentRef`) | Yes | Yes | Plus strict non-empty `[A-Za-z0-9.-]+` ref validation (`InvalidLicenseRef`) |
| `ParseMode` (`STRICT`, `LAX`, granular flags, `allow_unknown`) | Yes | Yes | Includes `ALLOW_IMPRECISE_LICENSES` & `ALLOW_POSTFIX_PLUS_ON_GPLS` presets |
| Shunting-yard RPN `Expression` parser & `canonicalize` | Yes | Yes | Left-associative RPN (O(1) eval stack on flat chains) |
| AST minimal-parens canonical printer (`Expression.canonical`) | No | Yes | Reconstructs canonical string directly from RPN |
| `Expression.evaluate` & `evaluate_with_failures` | Yes | Yes | Fixed 64-slot stack (0 heap allocs) + dynamic fallback for >64 depth |
| `Expression.is_osi_approved`, `is_fsf_libre`, `is_copyleft` | Manual via `evaluate` | Built-in | `is_copyleft` uses De Morgan duality |
| `Licensee.parse`, `Licensee.satisfies` | Yes | Yes | 100% parity (passes full 6×6 `gpl_pedantic`, `gfdl`, `bsd`, `lppl` suites) |
| `LicenseReq.matches` (GNU `-or-later` / `+` semantic matching) | No | Yes | `GPL-2.0-or-later` / `GPL-2.0+` matches `GPL-3.0-only` & `GPL-3.0-or-later` |
| `Expression.minimized_requirements` (up to 64 licensees) | Yes | Yes | Overflow-safe up to 64 bits |
| Full canonical license texts (`feature = "text"`) | Optional feature | Not included | Intentionally omitted in v0.1.0 to keep core WASM/binary footprint small |
| Heuristic license text detection (`feature = "detection"`) | Optional feature (`regex` + `unicode-normalization`) | Not included | Out of scope for zero-dependency pure core |

## Verification

```sh
BLOOD_DB=/tmp/blood-spdx-db BLOOD_PKG_CACHE=/tmp/blood-spdx-pkg-cache blood check
BLOOD_DB=/tmp/blood-spdx-db BLOOD_PKG_CACHE=/tmp/blood-spdx-pkg-cache blood test --engine vm
BLOOD_DB=/tmp/blood-spdx-db BLOOD_PKG_CACHE=/tmp/blood-spdx-pkg-cache blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`16268390871110557391`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 44-spdx Benchmark Workload (SPDX Expression Parse + Policy Evaluate + Requirement Minimization)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.130 ms/call | 0.169 ms/call | **Blood 1.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1688 KiB | 2272 KiB | -26% |
| **Native ELF binary** (stripped release) | 219.0 KiB | 447.1 KiB | -51% |
| **Release build time** (cold) | 1.5s | 2.4s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.287 ms/call | 0.217 ms/call | Rust 1.32× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 90.5 KiB / **30.2 KiB** | 118.7 KiB / 43.1 KiB | -30% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 67.7 KiB / **28.5 KiB** | 104.3 KiB / 40.0 KiB | -29% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=45 executed=45 passed=45 failed=0 skipped=0 refused=0` (0.77s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.29× faster natively** (`0.130 ms` vs `0.169 ms`) and Rust leads **1.32×** in WASM32 (-29% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -26% Peak RSS.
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

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)).
See [NOTICE.md](NOTICE.md) for upstream attributions to `EmbarkStudios/spdx` (`40df589f5cab505d1efa4fd07649ce283fdbc8e6`) and the SPDX License List (`v3.29.0`, CC0-1.0).
