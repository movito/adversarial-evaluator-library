# adversarial-evaluator-library

[![CI](https://github.com/movito/adversarial-evaluator-library/actions/workflows/ci.yml/badge.svg)](https://github.com/movito/adversarial-evaluator-library/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.7.0-blue.svg)](https://github.com/movito/adversarial-evaluator-library/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**A library of adversarial evaluators for AI-assisted document review.**

## Overview

Adversarial evaluation is the practice of using AI models to critically review documents, code, and specifications *before* they're finalized. Rather than waiting for bugs or issues to surface in production, adversarial evaluators stress-test your content by looking for gaps, inconsistencies, and potential problems.

This library provides **25 pre-configured evaluators** across **4 providers** (Anthropic, Google, OpenAI, Mistral), organized into **7 categories**. Each evaluator is tuned for specific review tasks—from quick formatting checks to deep reasoning analysis.

**Why use this library?**

- **Catch issues early**: Find problems in specs, docs, and code before implementation
- **Multi-model perspectives**: Different AI models catch different issues
- **Cost-optimized**: Choose fast/cheap evaluators for quick checks, powerful ones for critical reviews
- **Ready to use**: Pre-configured prompts and settings for common review tasks

## Quick Start

### Prerequisites

Install [adversarial-workflow](https://github.com/movito/adversarial-workflow) (v1.0.0+):

```bash
pip install adversarial-workflow
```

### 1. Set Up API Keys

```bash
export OPENAI_API_KEY=sk-...         # For OpenAI evaluators
export ANTHROPIC_API_KEY=sk-ant-...  # For Anthropic evaluators
export GEMINI_API_KEY=...            # For Google evaluators
export MISTRAL_API_KEY=...           # For Mistral evaluators
```

### 2. Browse and Install Evaluators

```bash
# See all available evaluators
adversarial library list

# Install specific evaluators
adversarial library install openai/fast-check
adversarial library install anthropic/claude-code

# Install all evaluators in a category
adversarial library install --category code-review
```

### 3. Run Your First Evaluation

```bash
# Run a quick check on a document
adversarial fast-check your-document.md

# Run a code review
adversarial code-reviewer-v2 src/main.py
```

### Upgrading Evaluators

```bash
# Check for updates
adversarial library check-updates

# Update a specific evaluator
adversarial library update fast-check

# Update all installed evaluators
adversarial library update --all --yes
```

## Available Evaluators

| Evaluator | Provider | Model | Category | Description |
|-----------|----------|-------|----------|-------------|
| `claude-quick` | Anthropic | claude-haiku-4-5 | quick-check | Fast validation using Claude Haiku 4.5 |
| `fast-check` | OpenAI | gpt-5.4-nano | quick-check | Fast validation for formatting and basic issues |
| `gemini-flash-v2` | Google | gemini-3-flash-preview | quick-check | Fast, cost-effective document assessment |
| `mistral-fast` | Mistral | mistral-small-2603 | quick-check | Fast Mistral review for large documents |
| `gemini-deep-v2` | Google | gemini-3.1-pro-preview | deep-reasoning | Extended reasoning for complex analysis |
| `gpt62-chain` | OpenAI | gpt-6.2-sol | deep-reasoning | Chain-of-thought for numerical verification (preview) |
| `gpt55-pro` | OpenAI | gpt-5.5-pro | deep-reasoning | Extended reasoning for complex multi-step analysis |
| `claude-adversarial` | Anthropic | claude-opus-4-7 | adversarial | Adversarial review for critical analysis |
| `gpt55-adversarial` | OpenAI | gpt-5.5 | adversarial | Deep adversarial reasoning for critical review |
| `gemini-pro` | Google | gemini-3.1-pro-preview | knowledge-synthesis | Large-context knowledge synthesis (1M tokens) |
| `gpt55-synthesis` | OpenAI | gpt-5.5 | knowledge-synthesis | Knowledge synthesis for cross-referencing |
| `gpt55-diversity` | OpenAI | gpt-5.5 | cognitive-diversity | Alternative perspectives and assumption auditing |
| `mistral-content` | Mistral | mistral-large-2512 | cognitive-diversity | Content review with alternative provider perspective |
| `claude-code` | Anthropic | claude-sonnet-4-6 | code-review | Security-focused code review |
| `gemini-code` | Google | gemini-3.1-pro-preview | code-review | Code review for security and quality |
| `gpt4o-code` | OpenAI | gpt-5.4 | code-review | Fast comprehensive code quality review |
| `gpt5-codex` | OpenAI | gpt-5.3-codex | code-review | Code-specialized review for deep code understanding |
| `code-reviewer-v2` | OpenAI | gpt-6.2-sol | code-review | Adversarial correctness review — edge cases, boundary conditions (preview) |
| `code-reviewer-fast-v2` | Google | gemini-3-flash-preview | code-review | Fast adversarial correctness check |
| `codestral-code-v2` | Mistral | codestral-2 | code-review | Code-focused review for scripts and configs (128K context) |
| `arch-review-v2` | OpenAI | gpt-6.2-sol | arch-review | Deep architectural review using GPT-6.2 Sol reasoning (preview) |
| `arch-review-fast-v2` | Google | gemini-3-flash-preview | arch-review | Fast architectural review using Gemini Flash |
| `claude-arch` | Anthropic | claude-opus-4-7 | arch-review | Architectural review from Anthropic's perspective |

## Categories

### quick-check
Fast, cost-effective evaluators for initial review. Use these for:
- Pre-commit sanity checks
- Formatting validation
- Spelling and grammar review
- **Evaluators**: `claude-quick`, `fast-check`, `gemini-flash-v2`, `mistral-fast`

### deep-reasoning
Extended analysis for complex content requiring careful thought:
- Technical specifications
- Architecture documents
- Complex logic verification
- **Evaluators**: `gemini-deep-v2`, `gpt62-chain`, `gpt55-pro`

### adversarial
Stress-testing and critical review to find edge cases:
- Security review
- Specification completeness
- Assumption validation
- **Evaluators**: `claude-adversarial`, `gpt55-adversarial`

### knowledge-synthesis
Large-context cross-referencing for comprehensive analysis:
- Documentation consistency
- Cross-document references
- Knowledge base review
- **Evaluators**: `gemini-pro`, `gpt55-synthesis`

### cognitive-diversity
Alternative model perspectives for broader coverage:
- Second-opinion reviews
- Cultural/regional considerations
- Bias detection
- **Evaluators**: `gpt55-diversity`, `mistral-content`

### arch-review
Structural and architectural code analysis:
- Architecture document review
- Design pattern validation
- Dependency and coupling analysis
- **Evaluators**: `arch-review-v2`, `arch-review-fast-v2`, `claude-arch`

### code-review
Specialized code and configuration analysis:
- Code quality review
- Security vulnerability detection
- Configuration validation
- Script analysis
- **Evaluators**: `claude-code`, `gemini-code`, `gpt4o-code`, `gpt5-codex`, `code-reviewer-v2`, `code-reviewer-fast-v2`, `codestral-code-v2`

## Usage Examples

### Basic Evaluation

```bash
# Evaluate a document with default settings
adversarial evaluate README.md

# Use a specific evaluator
adversarial evaluate --evaluator gemini-deep-v2 spec.md

# Evaluate multiple files
adversarial evaluate --evaluator fast-check docs/*.md
```

### Using Category-Based Selection

```bash
# Run all quick-check evaluators
adversarial evaluate --category quick-check document.md

# Run deep analysis
adversarial evaluate --category deep-reasoning architecture.md
```

### Programmatic Usage

```python
from adversarial_evaluator import Evaluator

# Load an evaluator
evaluator = Evaluator.load("fast-check")

# Run evaluation
result = evaluator.evaluate("path/to/document.md")

# Check results
print(result.verdict)  # PASSED, NEEDS_REVISION, or BLOCKED
print(result.findings)
```

## Configuration

Each evaluator is configured via a YAML file in `evaluators/<provider>/<name>/evaluator.yml`.

### Evaluator Configuration Structure

```yaml
name: fast-check
description: Fast validation using GPT-4o-mini
model: gpt-4o-mini
api_key_env: OPENAI_API_KEY
output_suffix: -fast-check.md
timeout: 180

prompt: |
  Your evaluation prompt here.

  {content}

  Include specific checks and output format.
```

### Configuration Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique evaluator identifier |
| `description` | Yes | Human-readable description |
| `model` | Yes | Model identifier |
| `api_key_env` | Yes | Environment variable for API key |
| `output_suffix` | No | Suffix for output files |
| `timeout` | No | Max execution time in seconds |
| `prompt` | Yes | Evaluation prompt with `{content}` placeholder |

### Adding Custom Evaluators

1. Create a new directory: `evaluators/<provider>/<name>/`
2. Add `evaluator.yml` with your configuration
3. Add `README.md` documenting the evaluator
4. Update `evaluators/index.json` with metadata

## API Keys

| Provider | Environment Variable | Get Key |
|----------|---------------------|---------|
| Anthropic | `ANTHROPIC_API_KEY` | [console.anthropic.com](https://console.anthropic.com/settings/keys) |
| OpenAI | `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com/api-keys) |
| Google | `GEMINI_API_KEY` | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| Mistral | `MISTRAL_API_KEY` | [console.mistral.ai](https://console.mistral.ai/codestral) |

**Cost estimates per evaluation:**
- Quick-check evaluators: ~$0.001-0.01
- Deep-reasoning evaluators: ~$0.05-0.20
- Knowledge-synthesis: ~$0.01-0.05

## Development

### Setup (Contributors)

```bash
git clone https://github.com/movito/adversarial-evaluator-library.git
cd adversarial-evaluator-library
pip install -e ".[dev]"
```

### Running Tests

```bash
# Run all tests (requires API keys)
pytest tests/ -v

# Run tests without API calls
pytest tests/ -v -m "not requires_api"

# Run specific test file
pytest tests/test_evaluators.py -v
```

### Project Structure

```
evaluators/
├── index.json           # Evaluator registry
├── anthropic/           # Anthropic/Claude evaluators (4)
│   ├── claude-adversarial/
│   ├── claude-arch/
│   ├── claude-code/
│   └── claude-quick/
├── google/              # Google/Gemini evaluators (6)
│   ├── arch-review-fast/
│   ├── code-reviewer-fast/
│   ├── gemini-code/
│   ├── gemini-deep/
│   ├── gemini-flash/
│   └── gemini-pro/
├── openai/              # OpenAI evaluators (18: 10 active + 8 deprecated)
│   ├── arch-review/         # deprecated → arch-review-v2
│   ├── arch-review-v2/
│   ├── code-reviewer/       # deprecated → code-reviewer-v2
│   ├── code-reviewer-v2/
│   ├── fast-check/
│   ├── gpt4o-code/
│   ├── gpt5-codex/
│   ├── gpt5-diversity/      # deprecated → gpt55-diversity
│   ├── gpt5-synthesis/      # deprecated → gpt55-synthesis
│   ├── gpt52-reasoning/     # deprecated → gpt55-adversarial
│   ├── gpt54-pro/           # deprecated → gpt55-pro
│   ├── gpt55-adversarial/
│   ├── gpt55-diversity/
│   ├── gpt55-pro/
│   ├── gpt55-synthesis/
│   ├── gpt62-chain/
│   ├── o1-mini-code/        # deprecated → code-reviewer-v2
│   └── o3-chain/            # deprecated → gpt62-chain
└── mistral/             # Mistral evaluators (4)
    ├── codestral-code/
    ├── magistral-reasoning/  # deprecated → mistral-deep
    ├── mistral-content/
    └── mistral-fast/
```

### Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-evaluator`
3. Add your evaluator following the configuration structure above
4. Add tests for your evaluator
5. Submit a pull request

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with [Agentive Starter Kit](https://github.com/movito/agentive-starter-kit)
