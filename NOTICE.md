# Third-Party Notices and Attribution

This package (`spdx`) is an independent, clean-room implementation of the SPDX License List
(v3.29.0), SPDX Annex IV license expression lexer/parser, canonicalizer, boolean evaluator,
and minimal requirement solver written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`,
zero I/O, zero external dependencies, compatible with native targets, the Blood BIR VM, and
freestanding `wasm32-unknown-unknown`).

## Upstream References Studied

### 1. `EmbarkStudios/spdx`
- **Repository:** <https://github.com/EmbarkStudios/spdx>
- **Commit studied:** `40df589f5cab505d1efa4fd07649ce283fdbc8e6` (tag `0.13.8`)
- **Original License:** Dual-licensed under Apache-2.0 OR MIT
- **Original Authors / Copyright:**
  - Copyright (c) Embark Studios (`opensource@embark-studios.com`)
  - Copyright (c) Jake Shadle (`jake.shadle@embark-studios.com`)

The compact postfix RPN expression design, `ParseMode` strict/lax compatibility rules,
`IMPRECISE_NAMES` legacy aliases, `Licensee.satisfies` semantics, `minimized_requirements`
solver, caret diagnostic formatting, and conformance test vectors were studied from
`EmbarkStudios/spdx` and re-implemented idiomatically in pure Blood.

### 2. SPDX License List Data (`spdx/license-list-data`)
- **Repository:** <https://github.com/spdx/license-list-data>
- **Version embedded:** `v3.29.0` (747 licenses including `NOASSERTION`, 86 exceptions)
- **Original License:** CC0-1.0 (Creative Commons Zero v1.0 Universal Public Domain Dedication)
- **Maintainer:** The Linux Foundation / SPDX Workgroup (<https://spdx.org/licenses/>)

## Specifications Implemented

- **SPDX Specification v2.3 / v3.0 — Annex IV (SPDX License Expressions):** operator precedence
  (`+` > `WITH` > `AND` > `OR`), grouping parentheses, `LicenseRef-`, `AdditionRef-`, and
  `DocumentRef-` identifier grammar (`[A-Za-z0-9.-]+`).
