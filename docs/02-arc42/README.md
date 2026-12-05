# arc42 architecture documentation

This folder follows the [arc42](https://arc42.org) template. Each of the twelve sections is in its own
file.

## Summary

GridWise is one Python web service built with FastAPI. It exposes a health endpoint, a root summary and one
planning endpoint. For each request it does four things in order. It asks a Gemini model to turn up to three
operator notes into a fixed set of directives. It normalizes and checks those directives in plain code. It
solves a 24-hour cost-minimizing battery and grid schedule as a linear program with PuLP and the CBC solver,
with HiGHS as the in-process fallback. It replays the result with a separate validator before it returns the
plan. When the model or the solver fails, the service still returns a valid plan with HTTP 200. The service
has no database. Its only state is an in-memory cache, so it runs as a single worker in a Docker container.

## Sections

| # | Section | What it covers |
|---|---------|----------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, interfaces, scope |
| 4 | [Solution strategy](04-solution-strategy.md) | Main technology and structure choices, with links to ADRs |
| 5 | [Building block view](05-building-block-view.md) | Modules and their responsibilities, with source paths |
| 6 | [Runtime view](06-runtime-view.md) | The four key scenarios as sequence diagrams, and the error responses |
| 7 | [Deployment view](07-deployment-view.md) | Build, CI, hosting, environments and environment variables |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Validation, errors, logging, configuration, secrets, concurrency |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Related documents: the [C4 model](../03-c4-model/README.md), the [ADR index](../04-adr/README.md) and the
[requirements traceability matrix](../05-rtm/README.md).

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md). Then look at
[C4 Level 2](../03-c4-model/02-container.md).
