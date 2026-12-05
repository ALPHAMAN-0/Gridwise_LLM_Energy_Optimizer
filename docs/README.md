# GridWise LLM Energy Optimizer: documentation

GridWise is a FastAPI service for the BUP CSE Fest 2026 preliminary round. It plans one 24-hour campus energy
schedule (grid, rooftop solar and battery) from a forecast and up to three free-text operator notes. A Google
Gemini model reads the notes, and the schedule is solved as a linear program with PuLP and CBC.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code, deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and the [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and [C4 deployment](03-c4-model/05-deployment.md) |

The top-level [README](../README.md) of the repository is the user-facing guide: quickstart, API reference,
configuration and deployment steps.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `e218254` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. ADR-0007 added. |
