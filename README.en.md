# AI Learning Roadmap: Builders × Leaders

[简体中文](README.md) · **English**

[![Link Check](https://github.com/luckliu2007/ai-ml-data-roadmap/actions/workflows/link-check.yml/badge.svg)](https://github.com/luckliu2007/ai-ml-data-roadmap/actions/workflows/link-check.yml)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](./LICENSE)

An output-driven AI learning framework, written in Chinese, for two kinds of learners:

- **AI application / product builders**: you don't have to start from the math, but you do have to put LLMs into real products and workflows, and prove that they work.
- **Managers and executives**: you need to judge where AI creates value in your industry, choose use cases, organize delivery and keep the risks under control.

> **About the language:** the pages are in Chinese, while most linked sources are English primary sources (model-vendor guides, standards, legal texts, annual reports). Browser translation of the Chinese pages works well.
>
> Looking for the research-engineer path instead (math, PyTorch, building an LLM from scratch)? See the AI category of the sister repo [github-learning-resources](https://github.com/luckliu2007/github-learning-resources/blob/main/categories/06-ai-ml-data.md).

## Why this framework

There is no shortage of AI material; what is missing is **order, selection and verification**.

1. **Primary sources first**: official vendor guides, original standards and regulations, authoritative annual reports. Commentary is only a supplement.
2. **Every module produces something**: a module is finished when you hand in something usable, not when you have read it.
3. **Evaluation first**: whether you build a product or make a decision, define what "good" looks like before you start.
4. **Facts vs. inferences**: every figure carries its source and date; numbers in AI go stale within six months.

## The roadmap at a glance

```mermaid
flowchart TD
    A["Self-assessment<br/>self-assessment.md"] --> B{"Pick a track"}
    B -->|"Put AI into products and workflows"| C["Builder · 12 weeks"]
    B -->|"Judge value, lead delivery, manage risk"| D["Leader · 8 weeks"]
    C --> C1["1 Models and selection"] --> C2["2 Prompt and context engineering"] --> C3["3 AI coding agents"] --> C4["4 Knowledge bases and RAG"] --> C5["5 Agents, tools and workflows"] --> C6["6 Evaluation-driven productization"] --> C7["Capstone: ship an AI app with an eval set"]
    D --> D1["1 What AI can and cannot do"] --> D2["2 Industry impact and value pools"] --> D3["3 Finding and ranking use cases"] --> D4["4 From pilot to scale"] --> D5["5 Risk, governance and compliance"] --> D6["6 Investment, metrics and AI strategy"] --> D7["Capstone: AI strategy memo + use-case portfolio"]
    C7 --> E["Re-assess against levels L1–L4"]
    D7 --> E
```

| Module | Builder track (12 weeks) | Leader track (8 weeks) |
| --- | --- | --- |
| 1 | Models: capabilities and selection | What AI can and cannot do today |
| 2 | Prompt and context engineering | Industry impact and value pools |
| 3 | AI coding agents | Finding and prioritizing use cases |
| 4 | Knowledge bases and RAG | From pilot to scale: organization and talent |
| 5 | Agents, tools and workflows (MCP / Skills) | Risk, governance and compliance (China / EU / US) |
| 6 | Evaluation-driven productization | Investment, measurement and AI strategy |
| Capstone | Ship an AI application with an eval set | An AI strategy memo plus a use-case portfolio |

## What's inside

| File | What it is |
| --- | --- |
| [best-practices-2026.md](best-practices-2026.md) | **2026 AI best practices**: this year's 10 technology and regulatory shifts, 13 practices for builders, 11 for leaders, and a 90-day action plan |
| [tech-radar-2026.md](tech-radar-2026.md) | **AI technology radar** based on Thoughtworks Technology Radar Vol. 35: AI techniques, tools, platforms and frameworks in four rings (Adopt / Trial / Assess / Hold), plus 14 anti-patterns |
| [ai-regulation-tracker.md](ai-regulation-tracker.md) | **AI compliance timeline**: key dates in China, the EU and international standards, with a minimum compliance checklist for companies |
| [framework.md](framework.md) | **Capability model**: 8 core concepts shared by both tracks, and four levels (L1–L4) for each track |
| [tracks/app-builder.md](tracks/app-builder.md) | **Builder track**: 12 weeks, 6 modules, 1 capstone project |
| [tracks/leader.md](tracks/leader.md) | **Leader track**: 8 weeks, 6 modules, 1 AI strategy memo |
| [self-assessment.md](self-assessment.md) | Level-by-level self-check: take it before you start and again after each module |
| [resources.md](resources.md) | Master resource table (track, description, language, cost) |
| [templates/](https://github.com/luckliu2007/ai-ml-data-roadmap/tree/main/templates) | Use-case canvas, eval plan, model-selection scorecard, AI pilot charter, AI strategy memo, agent authorization checklist, employee AI-use policy, AI incident runbook, weekly learning log |

## How to start

1. Place yourself with [self-assessment.md](self-assessment.md) (most people start at L1).
2. Pick a track. If you want both, do the leader track first (8 weeks) to build judgment, then the builder track.
3. Keep a weekly rhythm of **3 hours of study + 2 hours hands-on + 30 minutes of review**, using the [weekly log template](templates/weekly-log.md).
4. Deliver each module's output before you move on.
5. To keep a record of your progress, fork the repo and tick the checklists and fill in the weekly logs in your copy: every commit is a learning record. To get updates from this repo, click Watch → All Activity.

## Maintenance

- Links are checked automatically every Monday by [Link Check](https://github.com/luckliu2007/ai-ml-data-roadmap/actions/workflows/link-check.yml).
- A daily [content radar](https://github.com/luckliu2007/content-radar) flags archived, deleted or renamed GitHub projects and surfaces new candidates; candidates are added only after manual review.
- Resources are reviewed every quarter. Changes are logged in [CHANGELOG.md](CHANGELOG.md); standards, regulations and annual reports that need re-checking are tracked in [ROADMAP.md](ROADMAP.md).

## Contributing

Issues and pull requests in English are welcome. The issue forms are in Chinese, but answers in English are fine: [suggest a resource](https://github.com/luckliu2007/ai-ml-data-roadmap/issues/new?template=resource-suggestion.yml), [report a broken link](https://github.com/luckliu2007/ai-ml-data-roadmap/issues/new?template=broken-link.yml), [report a factual error](https://github.com/luckliu2007/ai-ml-data-roadmap/issues/new?template=content-error.yml) (please link the official source). Inclusion rules are in [CONTRIBUTING.md](CONTRIBUTING.md); AI coding agents should read [AGENTS.md](AGENTS.md) first.

## License

[CC0 1.0](LICENSE). This repo only curates and designs the learning path; linked third-party content remains under its own copyright.
