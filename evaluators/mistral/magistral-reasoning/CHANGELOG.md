# Changelog — magistral-reasoning

## 1.1.0 — 2026-12-04

### Deprecated

- `magistral-reasoning` is deprecated in favor of `mistral-deep`.
- Mistral retired `magistral-medium-2509` on 2026-07-31. This evaluator no longer runs.
- Migrate consumers to `mistral-deep`.

## [1.0.0] - 2026-04-16

### Added

- Initial evaluator configuration using Magistral Medium 1.2 (magistral-medium-2507)
- 4-phase deep reasoning protocol (Decomposition, Independent Verification, Assumption Sensitivity, Logical Completeness)
- Step-by-step verification output with show-your-work format
- Assumption Risk Map (sensitivity x likelihood-of-change matrix)
- Three-level verdict: SOUND, NEEDS_REVISION, UNRELIABLE
