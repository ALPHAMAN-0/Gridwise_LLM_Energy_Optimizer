# 9. Architecture decisions

Each decision is recorded as an ADR in [the ADR folder](../adr/README.md). Status
and dates come from the ADR files. Dates are `unknown` where the repository does
not show them.

| ADR | Title | Status | Date | Section where it applies |
|-----|-------|--------|------|--------------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | All |
| [0002](../adr/0002-python-fastapi-pydantic-api.md) | Use Python with FastAPI and Pydantic v2 for the API | accepted | unknown | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
| [0003](../adr/0003-linear-programming-optimizer.md) | Solve the schedule as a linear program with PuLP and CBC | accepted | unknown | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
| [0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | Use the LLM to produce an intermediate form and let code do the arithmetic | accepted | unknown | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0005](../adr/0005-always-answer-degradation-ladder.md) | Always answer through a degradation ladder | accepted | unknown | [§6](06-runtime-view.md), [§10](10-quality-requirements.md) |
| [0006](../adr/0006-docker-render-single-worker.md) | Ship as a Docker image on Render with one worker and no database | accepted | unknown | [§7](07-deployment-view.md) |
