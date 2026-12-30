# Changelog

All notable changes to `spdx` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Embedded complete **SPDX License List v3.29.0** (`747` licenses including `NOASSERTION`, `86` exceptions, `33` imprecise legacy aliases) in Struct-of-Arrays `const` tables (`identifiers.blood`, `exceptions.blood`).
- Zero-allocation O(log n) exact and case-insensitive binary search (`license_id`, `license_id_ignore_case`, `exception_id`, `exception_id_ignore_case`), zero-allocation `gnu_license_id`, and zero-allocation `imprecise_license_id`, verified under `@budget(max_heap_allocs: 0)`.
- Full SPDX Annex IV lexer (`lexer.blood`) with strict `[A-Za-z0-9.-]+` validation for `LicenseRef-`, `AdditionRef-`, and `DocumentRef-`, Unicode whitespace handling, and configurable `ParseMode` (`STRICT`, `LAX`, `ALLOW_IMPRECISE_LICENSES`, `ALLOW_POSTFIX_PLUS_ON_GPLS`, `allow_unknown`).
- Shunting-yard parser (`expression.blood`) producing compact linear postfix RPN (`Vec<ExprNode>`), string canonicalizer (`Expression.canonicalize`), AST minimal-parentheses canonical printer (`Expression.canonical`), and rich caret-formatted `ParseError` diagnostics with exact byte spans.
- Linear RPN evaluator (`eval.blood`) using a fixed 64-slot boolean stack with zero heap allocations (plus dynamic fallback for >64 nested parens), `evaluate_with_failures`, `evaluate_with_req_failures`, `is_osi_approved`, `is_fsf_libre`, `is_copyleft` (De Morgan semantics), and `satisfies`.
- `LicenseReq.matches` (supporting both SPDX `+` and GNU `-or-later` version compatibility with exact exception matching) and `Licensee.satisfies` (100% `EmbarkStudios/spdx` parity).
- Priority-preserving minimal license requirement solver `Expression.minimized_requirements` (`minimize.blood`).
- Comprehensive conformance test suite (45 tests covering upstream `spdx_list.rs`, `lexer.rs`, `validation.rs`, `check.rs`, `licensee.rs`, `expression.rs`, zero-alloc budgets, and `std.Tape` property tests).
