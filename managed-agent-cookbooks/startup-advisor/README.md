# Startup Advisor — managed-agent template

## Overview

Procedures, corporate docs, audit/DD readiness, growth plan → investor deck, kept mutually consistent. Same source as the [`startup-advisor`](../../plugins/agent-plugins/startup-advisor) Cowork plugin — this directory is the Managed Agent cookbook for `POST /v1/agents`.

## Deploy

```bash
export ANTHROPIC_API_KEY=sk-ant-...
../../scripts/deploy-managed-agent.sh startup-advisor
```

No MCP connectors required — the agent works from documents the company provides in its workspace.

## Steering events

See [`steering-examples.json`](./steering-examples.json).

## Security & handoffs

Company documents (contracts, financials, prior decks) are untrusted input — the read-only leaves inventory and review them; nothing they read can reach a tool with side effects except through the orchestrator's approved artifact content. Exactly one worker holds `Write`:

| Leaf | Tools | Connectors |
|---|---|---|
| `records-researcher` | `Read`, `Grep`, `Glob` | None |
| `readiness-reviewer` | `Read`, `Grep` | None |
| **`doc-writer`** (Write-holder) | `Read`, `Write`, `Edit` | None |

Artifacts land in `./out/` — markdown packs plus registers/model via `xlsx-author` and the deck via `pptx-author`. The orchestrator stops for founder review after the gap assessment and before final investor-facing renders.

**Handoff:** when the objective needs a valuation model or sell-side material, the orchestrator emits a `handoff_request` for `model-builder` or `pitch-agent`; `scripts/orchestrate.py` routes it as a new steering event. Constitutive legal documents always ship marked as drafts for counsel review.
