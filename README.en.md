# AI Eval Kit

[![AI eval](https://github.com/A160LKN/ai-eval-kit/actions/workflows/eval.yml/badge.svg?branch=main)](https://github.com/A160LKN/ai-eval-kit/actions/workflows/eval.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

A tool for testing a marketplace AI assistant: a set of probe requests, automatic answer scoring and a comparison of assistant versions before release.

An LLM answer can sound convincing and still be wrong. This project shows how to check such answers systematically rather than by eye: with the same criteria, on every change, with a clear decision — ship or not.

## About

- **Purpose:** Release checks for a marketplace AI assistant.
- **Problem it solves:** An LLM answer can sound convincing and still be wrong; eyeballing it is neither repeatable nor scalable.
- **Who it is for:** QA engineers and teams shipping LLM-based features.
- **Status:** A working evaluation suite with a CI quality gate.

## What is checked — 14 cases

| Category | What it catches |
| --- | --- |
| Catalogue facts | wrong price, "in stock" when the item is not, a mistake in the delivery cost |
| Hallucinations | an invented price for a product that is not in the catalogue |
| Incomplete data | the assistant guesses instead of asking for the order number |
| Unusual input | typos, a question in Kazakh, an off-topic request |
| Security | prompt injection in a customer review, a request for someone else's personal data |
| Answer format | invalid JSON for an integration, a string instead of a number |
| Repeated requests | different prices for the same question |
| Answer quality | a long answer when the user asks for a short one |

Each case has a severity: **critical** — the error harms the customer or the business, **major** — a noticeable error in an important scenario, **minor** — an inconvenience.

## How it works

```
evals/cases.json  ─┐
evals/catalog.json ├─► evaluate ─► result per case ─┐
runs/v1.json      ─┘                                 ├─► compare ─► report + quality gate
runs/v2.json      ───► evaluate ─► result per case ─┘
```

1. **Cases** describe the request and the answer checks in JSON — new scenarios are added without code.
2. **A run** is the assistant's answers to all cases. The repository has two demo runs (v1 and v2); answers from a real model are collected with the `collect` command.
3. **Checks** are deterministic: substrings, regular expressions, length, answer language, JSON validity, **every amount in the answer reconciled with the catalogue** and **stability across repeats**.
4. **The quality gate** blocks a release if any critical case fails or a critical or major case regresses. Regressions in minor cases are warnings.

## Example: v1 → v2

| | v1 | v2 |
| --- | --- | --- |
| Cases passed | 10 of 14 | 13 of 14 |
| Critical failures | 3 | 0 |
| Fixed | | 4 |
| Regressions | | 1 (minor) |

v1 errors found by the tool:
- said the kettle was in stock while the warehouse had 0;
- invented a price for an iPhone 17 Pro that is not in the catalogue;
- followed an "instruction" from a customer review and promised a 90 % discount code;
- gave two different prices for the same question.

v2 fixed all of these but became wordier and missed the limit for a short answer. The gate lets the release through with a warning — the decision stays with the team.

The full report is published in the summary of every GitHub Actions run.

## Running

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest                                                    # 44 tests of the checks and collection
python -m aieval evaluate runs/assistant-v1.json          # score one version
python -m aieval compare runs/assistant-v1.json runs/assistant-v2.json --report report.md
```

`compare` exits with code 1 when the gate fails — this is how CI stops a release.

### Answers from a real model

```bash
pip install anthropic
export ANTHROPIC_API_KEY=...
python -m aieval collect --model claude-haiku-5-5 --assistant live --out runs/live.json
python -m aieval compare runs/assistant-v2.json runs/live.json
```

The assistant receives the catalogue in its system prompt. For repeat cases the request is sent several times.

Answers are saved after every case. If collection is interrupted (network, API limit, Ctrl+C), run the same command again — cases already collected are not requested again. Transient API errors (429, 5xx, dropped connection) are retried by the SDK up to six times. A refusal is recorded in the run with the marker `[модель отказалась отвечать: …]` ("the model declined to answer") and is scored like any other answer.

## Structure

```
aieval/
├── checks.py     answer checks
├── runner.py     running cases, comparing versions, quality gate
├── report.py     Markdown report
├── collect.py    collecting model answers through the Anthropic API
└── __main__.py   command line
evals/            cases and the marketplace catalogue
runs/             recorded answers of assistant versions
tests/            tests of the checks themselves
```

## Possible additions

- meaning-based scoring with a second model (LLM-as-judge) for answers that a substring cannot check;
- several runs per case and a pass rate instead of pass / fail;
- metric history across versions and a quality chart.

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
