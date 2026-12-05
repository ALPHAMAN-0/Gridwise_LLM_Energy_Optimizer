# Architecture Decision Records

This folder records the significant technical decisions of the GridWise LLM Energy Optimizer in the
[MADR](https://adr.github.io/madr/) format (version 4): one file per decision, numbered, never deleted.
The blank template is [template.md](template.md).

ADR-0001 is the format decision. ADR-0002 to ADR-0007 were backfilled from the code on 2026-12-05 and
converted to MADR on 2026-12-06. Each of them says so in its More Information section. Their dates are
the first commit that added the evidence files.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-python-fastapi-pydantic-api.md) | Use Python with FastAPI and Pydantic v2 for the API | accepted | 2026-09-18 |
| [0003](0003-linear-programming-optimizer.md) | Solve the schedule as a linear program with PuLP and CBC | accepted | 2026-09-18 |
| [0004](0004-llm-as-intermediate-form-interpreter.md) | Use the LLM to produce an intermediate form and let code do the arithmetic | accepted | 2026-09-18 |
| [0005](0005-always-answer-degradation-ladder.md) | Always answer through a degradation ladder | accepted | 2026-09-18 |
| [0006](0006-docker-render-single-worker.md) | Ship as a Docker image on Render with one worker and no database | accepted | 2026-09-18 |
| [0007](0007-gemini-model-and-key-cascade.md) | Use Google Gemini with an ordered model and key cascade under a fixed time budget | accepted | 2026-09-18 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Never reuse a number.
2. Fill it in with `status: proposed`, and commit it with the code change (or open a pull request with it).
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
