# Changelog — code-reviewer-v2

## 1.0.0 — 2026-12-04

### Added

- Initial preview release on `gpt-6.2-sol`
- Replaces `code-reviewer` (`o3`), which is now deprecated: OpenAI shuts down `o3` on 2026-12-11
- Prompt and output schema copied verbatim from `code-reviewer` to preserve the consumer contract

### Notes

- `status: preview` until the model ID is verified against a live `models.list` call and the evaluator has run end to end
- Timeout carried over from `code-reviewer`; not yet measured on `gpt-6.2-sol`
