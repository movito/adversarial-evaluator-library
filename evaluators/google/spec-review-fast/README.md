# spec-review-fast

Fast readiness review of a task spec before it is delegated.

## Overview

Reviews a task spec or issue description, not code. It asks what would make an agent working alone guess, stall or build the wrong thing: acceptance criteria nobody could check, scope with no edge, facts about the codebase that are assumed, and steps only a person can do.

The evaluator sees only the text it is given. The prompt forbids it from stating how the code works; where the spec leans on such a fact, it asks whether the fact was verified.

## Use Cases

- **Before delegation**: harden an issue before an agent starts on it
- **Tracker gate**: the check between "Spec review" and "Ready"
- **Spec drafting**: get the questions only the author can answer, in one pass

## Model

- **Model**: `gemini/gemini-3-flash-preview`
- **Provider**: Google
- **Category**: spec-review
- **Timeout**: 180s

A Google model keeps the review independent of a spec written by a Claude- or GPT-based agent.

## Example Usage

```bash
# A task file
adversarial spec-review-fast .kit/tasks/2-todo/TASK-0042-example.md

# An issue description from another tool (pipe mode)
cat issue.md | adversarial spec-review-fast - --json --source LIN-42
```

## Output

1. **Readiness table**: six dimensions (outcome, acceptance criteria, scope, assumptions, human-only steps, verification)
2. **Findings**: BLOCKER, GAP or RISK, each with replacement wording for the spec
3. **Questions for the author**: only what the author alone can answer
4. **What's good**
5. **Verdict**: APPROVED, REVISION_SUGGESTED or RESTRUCTURE_NEEDED

## When to Use

| Scenario | Use spec-review-fast? |
|----------|-----------------------|
| Task spec or issue before delegation | Yes |
| Design or architecture document | No, use arch-review |
| Code or a diff | No, use code-reviewer-fast-v2 |
| Fact-checking a written argument | No, use claude-adversarial |

## Status

`preview`: the prompt has not yet been run against a set of real specs. Expect the focus areas and ratings to change.
