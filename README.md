# TokenMeter

**A zero-dependency, local-first CLI spend HUD for multi-provider LLM usage — so your Friday experiment doesn't become Monday's billing surprise.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/node-%3E%3D18-brightgreen.svg)](./package.json)
[![Zero Runtime Deps](https://img.shields.io/badge/runtime%20deps-0-success.svg)](./package.json)

---

## The Problem

If you bounce between OpenAI, Anthropic, Gemini, DeepSeek, Groq, and local Ollama in the same afternoon, you have no single place to see what you've actually spent today. Provider billing dashboards lag by hours, live in four different browser tabs, and the "observability" SaaS platforms want you to route your prompts through their proxy just to add up two numbers.

`tokenmeter` keeps it boring and local: a single zero-dependency CLI that prices token counts across providers, logs them to `~/.tokenmeter/ledger.json`, and prints a clean terminal HUD against your daily USD budget. No proxy, no API keys, no telemetry.

---

## 60-Second Quickstart

```bash
# Preview the cost of a model call before running it
npx tokenmeter calc --model claude-3-5-sonnet --input 10000 --output 2000

# Record a completed call to your local ledger
npx tokenmeter record --model gpt-4o --input 4500 --output 600

# Set your daily budget threshold (default: $5.00)
npx tokenmeter set-budget 10.00

# View today's spend HUD, budget bar, and per-model breakdown
npx tokenmeter status

# Clear local usage records
npx tokenmeter reset
```

### Run Tests Locally

```bash
npm test
```

---

## How It Works

```mermaid
flowchart LR
    A[CLI Input / Token Counts] --> B[Built-In Provider Pricing Table]
    B --> C["Local Ledger (~/.tokenmeter/ledger.json)"]
    C --> D[Daily Spend & Budget HUD]
```

- **100% Local-First Privacy:** Every calculation runs offline and writes only to `~/.tokenmeter/ledger.json`. Nothing leaves your machine.
- **Zero Runtime Dependencies:** Pure Node.js ESM using only built-in `node:fs`, `node:path`, and `node:os` modules.
- **Daily Budget Guardrail:** Tracks today's spend against your configured USD ceiling, renders a terminal progress bar, and flags an alert when your daily threshold is exceeded.
- **Built-In Multi-Provider Pricing:** Out-of-the-box per-million input/output token rates for:
  - **OpenAI:** `gpt-4o`, `gpt-4o-mini`, `o1`, `o3-mini`
  - **Anthropic:** `claude-3-5-sonnet`, `claude-3-5-haiku`, `claude-3-opus`
  - **Google:** `gemini-2.0-flash`, `gemini-1.5-pro`, `gemini-1.5-flash`
  - **DeepSeek:** `deepseek-chat`
  - **Groq:** `llama-3.3-70b`
  - **Local:** `ollama` (`$0.00`)
  - Unknown models fall back cleanly to a generic rate instead of crashing your pipeline.

---

## Documentation & Governance

- [ARCHITECTURE.md](./ARCHITECTURE.md) — System flow and failure modes
- [SECURITY.md](./SECURITY.md) — Local-first security and disclosure policy
- [CONTRIBUTING.md](./CONTRIBUTING.md) — Contributing guidelines
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) — Community standards
- [LICENSE](./LICENSE) — MIT License
