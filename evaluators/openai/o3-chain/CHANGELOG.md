# Changelog

## 1.1.0 — 2026-12-04

### Deprecated

- `o3-chain` is deprecated in favor of `gpt62-chain`.
- OpenAI shuts down `o3` on 2026-12-11. After that date this evaluator no longer runs.
- Migrate consumers to `gpt62-chain`.

## [1.0.0] - 2025-01-31

### Added
- Initial release
- Chain-of-thought verification prompt
- Structured output format for calculations
- Validated timeout (180s, typical 30-40s)

### Validated
- GTX-0005: Consistent performance on numerical documents
