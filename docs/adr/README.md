# Architecture Decision Records

This folder records the architecture decisions for GridWise. Each record is short
and explains one decision, its context and its consequences. The format is Nygard
style, from [adr.github.io](https://adr.github.io). The template is
[template.md](template.md).

Records 0002 to 0006 were reconstructed from the code on 2026-12-05. They are
marked "Backfilled" in each file.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-python-fastapi-pydantic-api.md) | Use Python with FastAPI and Pydantic v2 for the API | accepted | unknown |
| [0003](0003-linear-programming-optimizer.md) | Solve the schedule as a linear program with PuLP and CBC | accepted | unknown |
| [0004](0004-llm-as-intermediate-form-interpreter.md) | Use the LLM to produce an intermediate form and let code do the arithmetic | accepted | unknown |
| [0005](0005-always-answer-degradation-ladder.md) | Always answer through a degradation ladder | accepted | unknown |
| [0006](0006-docker-render-single-worker.md) | Ship as a Docker image on Render with one worker and no database | accepted | unknown |

To add a decision, copy [template.md](template.md) to the next free number, fill
it in, and add a row to this table and to the list in
[section 9](../architecture/09-architecture-decisions.md). Never rewrite an
accepted record. Supersede it with a new record instead.
