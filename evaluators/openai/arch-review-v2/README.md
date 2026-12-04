# arch-review-v2

Deep architectural review using GPT-6.2 Sol reasoning.

## Overview

Architectural-level code review. Unlike line-level review (bugs, style), this evaluator looks at structure: coupling, cohesion, API design, pattern consistency and growth readiness.

Replaces [`arch-review`](../arch-review/), which ran on `o3`. OpenAI shuts down `o3` on 2026-12-11 and names `gpt-6.2-sol` as the replacement. The prompt and output schema are unchanged.

## Use Cases

- **Design doc conformance**: check an implementation against its design document
- **Coupling analysis**: tight coupling, circular dependencies, dependency direction
- **API surface review**: is the public API minimal, intuitive and consistent?
- **Pattern consistency**: does new code follow the project's conventions?
- **Growth assessment**: how will the structure hold as complexity grows?

## Model

- **Model**: `gpt-6.2-sol`
- **Provider**: OpenAI
- **Category**: arch-review
- **Timeout**: 600s (carried over from `arch-review`; not yet measured on this model)

## Example Usage

```bash
adversarial arch-review-v2 src/your_project/bus.py
```

## Output

1. **Architecture Summary**
2. **Design Adherence Table**: concept independence, API quality, coupling, cohesion, pattern consistency
3. **Architectural Findings**: STRUCTURAL, COUPLING, API or PATTERN
4. **Positive Decisions**
5. **Growth Risk Assessment**
6. **Verdict**: APPROVED, REVISION_SUGGESTED or RESTRUCTURE_NEEDED

## When to Use

| Scenario | Use arch-review-v2? |
|----------|---------------------|
| Foundational modules (data models, core abstractions) | Yes |
| Pre-merge review of architectural components | Yes |
| After major refactors | Yes |
| Quick PR review | No, use arch-review-fast-v2 |
| Line-level bug finding | No, use code-reviewer-v2 |

## Status

`preview`: the model ID has not been verified against a live `models.list` call, and the evaluator has not been run end to end. Cost and typical response time are not yet measured.

## See Also

- [arch-review-fast-v2](../../google/arch-review-fast-v2/): faster and cheaper, on Gemini 3 Flash
- [claude-arch](../../anthropic/claude-arch/): the same review from another provider
