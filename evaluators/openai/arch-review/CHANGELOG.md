# arch-review Changelog

## 1.1.0 — 2026-12-04

### Deprecated

- `arch-review` is deprecated in favor of `arch-review-v2`.
- OpenAI shuts down `o3` on 2026-12-11. After that date this evaluator no longer runs.
- Migrate consumers to `arch-review-v2`.

## 1.0.0 (2026-02-13)

- Initial release
- Deep architectural review using OpenAI o1
- Focus areas: coupling, cohesion, API surface, pattern consistency, growth readiness
- Verdict levels: APPROVED, REVISION_SUGGESTED, RESTRUCTURE_NEEDED
