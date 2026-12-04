# gpt62-chain

Chain-of-thought reasoning using GPT-6.2 Sol.

## Overview

Multi-step reasoning for complex logical and numerical analysis.

Replaces [`o3-chain`](../o3-chain/), which ran on `o3`. OpenAI shuts down `o3` on 2026-12-11 and names `gpt-6.2-sol` as the replacement. The prompt and output schema are unchanged.

## Use Cases

- Verifying complex calculations
- Multi-step scenario analysis
- Checking regulatory interpretation
- Numerical validation
- Step-by-step verification of a logical argument

## Model

- **Model**: `gpt-6.2-sol`
- **Provider**: OpenAI
- **Category**: deep-reasoning
- **Timeout**: 180s (carried over from `o3-chain`; not yet measured on this model)

## Example Usage

```bash
adversarial gpt62-chain analysis.md
```

## When to Use

**Best for:**
- Documents with calculations or numbers
- Multi-step logical arguments
- Financial or technical analysis

**Not ideal for:**
- Narrative content without calculations
- Quick formatting checks (use `fast-check`)

## Status

`preview`: the model ID has not been verified against a live `models.list` call, and the evaluator has not been run end to end. Cost and typical response time are not yet measured.

## Related Evaluators

- `gpt55-adversarial`: adversarial argument review
- `fast-check`: quick validation
