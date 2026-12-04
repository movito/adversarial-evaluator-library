# code-reviewer-v2

Adversarial correctness review: finds edge-case bugs that checklist reviews miss.

## Overview

Adversarial correctness analysis on GPT-6.2 Sol. Unlike security-focused reviewers (`claude-code`, `gemini-code`), this evaluator looks at logic: edge cases, boundary conditions, type assumptions and test gaps. For every function it asks how the code could break.

Replaces [`code-reviewer`](../code-reviewer/), which ran on `o3`. OpenAI shuts down `o3` on 2026-12-11 and names `gpt-6.2-sol` as the replacement. The prompt and output schema are unchanged.

## Use Cases

- **Edge case analysis**: empty inputs, prefix collisions, boundary values, type mismatches
- **Logic error detection**: tracing execution through every code path
- **Test gap identification**: edge cases set against test coverage
- **Interaction analysis**: shared state across functions, order-of-operations bugs

## When to Use

Use it after automated bot reviews and before human review.

| Scenario | Use code-reviewer-v2? |
|----------|-----------------------|
| Feature PR with new logic | Yes |
| Bug fix with edge cases | Yes |
| Refactoring with no new logic | Skip |
| Docs-only changes | Skip |
| Quick style fix | No, use code-reviewer-fast-v2 |

## Model

- **Model**: `gpt-6.2-sol`
- **Provider**: OpenAI
- **Category**: code-review
- **Timeout**: 600s (carried over from `code-reviewer`; not yet measured on this model)

## Example Usage

```bash
adversarial code-reviewer-v2 .adversarial/inputs/TASK-001-code-review-input.md
```

Include full file content in the input, not diffs or excerpts. The evaluator needs imports, error handling and module-level state to reason correctly.

## Output

1. **Summary**
2. **Findings**: CORRECTNESS, ROBUSTNESS, TESTING or INTERACTION
3. **Edge Cases Verified Clean**
4. **Test Gap Summary**
5. **Verdict**: PASS, CONCERNS or FAIL

| Verdict | Meaning | Action |
|---------|---------|--------|
| **PASS** | No correctness bugs, adequate test coverage | Proceed to human review |
| **CONCERNS** | No confirmed bugs, but untested edge cases | Address gaps, then proceed |
| **FAIL** | Correctness bugs found | Fix before merge |

## Status

`preview`: the model ID has not been verified against a live `models.list` call, and the evaluator has not been run end to end. Cost and typical response time are not yet measured.

## See Also

- [code-reviewer-fast-v2](../../google/code-reviewer-fast-v2/): fast variant on Gemini 3 Flash
- [gemini-code](../../google/gemini-code/): security and quality review
