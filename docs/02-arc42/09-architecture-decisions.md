# 9. Architecture decisions

Each significant decision is recorded as an ADR in [the ADR folder](../04-adr/README.md). The status and
dates come from the ADR files.

| ADR | Title | Status | Date | Section where it applies |
|-----|-------|--------|------|--------------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | All |
| [0002](../04-adr/0002-python-fastapi-pydantic-api.md) | Use Python with FastAPI and Pydantic v2 for the API | accepted | 2026-09-18 | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
| [0003](../04-adr/0003-linear-programming-optimizer.md) | Solve the schedule as a linear program with PuLP and CBC | accepted | 2026-09-18 | [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |
| [0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | Use the LLM to produce an intermediate form and let code do the arithmetic | accepted | 2026-09-18 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
| [0005](../04-adr/0005-always-answer-degradation-ladder.md) | Always answer through a degradation ladder | accepted | 2026-09-18 | [§6](06-runtime-view.md), [§10](10-quality-requirements.md) |
| [0006](../04-adr/0006-docker-render-single-worker.md) | Ship as a Docker image on Render with one worker and no database | accepted | 2026-09-18 | [§7](07-deployment-view.md) |
| [0007](../04-adr/0007-gemini-model-and-key-cascade.md) | Use Google Gemini with an ordered model and key cascade under a fixed time budget | accepted | 2026-09-18 | [§4](04-solution-strategy.md), [§8](08-crosscutting-concepts.md) |
