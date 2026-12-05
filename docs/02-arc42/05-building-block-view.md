# 5. Building block view

This section shows how the code is divided into modules and what each module is responsible for.

## Level 1: the service

All production code is in the `app/` package. The modules call one another in the order of the pipeline,
and `schemas.py` is shared by most of them. The component view with the same names is in
[C4 Level 3](../03-c4-model/03-component.md), and the container view is in
[C4 Level 2](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| HTTP Routes | Routes, startup and shutdown, error mapping to 400, 422 and 500, the 25 second deadline | `app/main.py` |
| Data Models | Pydantic request and response models, the directive whitelist and key sets, the 0.01 tolerance, the constraint arrays | `app/schemas.py` |
| Request Pipeline | Orders the stages, picks the planning tier, builds totals and the summary, makes the emergency plan | `app/pipeline.py` |
| Note Interpreter | Prompt and response schema, the one model call, normalization, the one re-ask, the cache | `app/interpreter.py` |
| Gemini Client | Gemini REST calls, model cascade, key rotation, timeouts, global budget, concurrency limit | `app/llm.py` |
| Guardrails | Validates each interpreted entry and turns invalid entries into `no_op` | `app/guardrails.py` |
| Constraint Builder | Folds the directives into five 24-value arrays | `app/directives.py` |
| LP Optimizer | Builds and solves the LP, picks the solver, builds the post-solve plan | `app/optimizer.py` |
| Replay Validator | Independent hour-by-hour check of a plan, and the totals | `app/validator.py` |
| Fallback Planner | Solar first, grid for the rest, battery idle | `app/fallback.py` |
| Settings | Reads the environment variables once, loads a local env file if present, hides keys in the representation | `app/config.py` |
| Rule-based Reader | Regex reader for degraded mode. It is tested, but no runtime path calls it. | `app/rule_fallback.py` |
| Package marker | Empty file that marks `app` as a package | `app/__init__.py` |

The module `app/rule_fallback.py` is imported only by its test file, `tests/test_rule_fallback.py`.
See [section 11](11-risks-and-technical-debt.md), risk R-04.

## Level 2: inside the API Service

The component diagram is in [C4 Level 3](../03-c4-model/03-component.md#api-service). Two blocks have
internal structure worth a closer look: the note interpreter and the planner.

### Note interpretation

```mermaid
flowchart LR
    Notes["Operator notes"] --> Key["Cache key from notes and capacity"]
    Key -->|"hit"| Cached["Cached validated result"]
    Key -->|"miss"| Prompt["Prompt and response schema"]
    Prompt --> Call["Single model call"]
    Call --> Norm["Normalize: hours, factors, kWh"]
    Norm --> Gate["Guardrails enforce"]
    Gate -->|"problems and budget left"| Reask["One re-ask with the problems listed"]
    Reask --> Norm
    Gate -->|"clean"| Store["Store in cache"]
    Reask --> Store
```

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Prompt and schema | Rules, examples and the JSON schema sent with each call | `app/interpreter.py` |
| Normalization | End-exclusive hour expansion, midnight wrap, percent arithmetic, percent of capacity to kWh | `app/interpreter.py` |
| Interpretation Cache | Least-recently-used cache of validated results, capped by `CACHE_SIZE` | `app/interpreter.py` |
| Model cascade | Tries each model in order. For each model it tries each key, all inside the time budget. A 404 skips to the next model. | `app/llm.py` |
| Thinking fallback | If a model rejects the thinking configuration, the same model is retried once without it | `app/llm.py` |

### Planning

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Solver order | Candidate order CBC, then HiGHS, then a system CBC. The warm-up picks the first that works. | `app/optimizer.py` |
| Strict and elastic models | The strict LP has every directive as a hard constraint. The elastic LP adds penalized slack on grid caps and reserves. | `app/optimizer.py` |
| Post-solve | Keeps only the net battery flow, computes grid and solar in closed form, rounds to 6 decimals | `app/optimizer.py` |
| Tier selection | Strict LP, then elastic LP only if the strict LP is infeasible, then the fallback plan | `app/pipeline.py` |

**Evidence:** `app/main.py`, `app/schemas.py`, `app/pipeline.py`, `app/interpreter.py`, `app/llm.py`, `app/guardrails.py`, `app/directives.py`, `app/optimizer.py`, `app/validator.py`, `app/fallback.py`, `app/config.py`, `app/rule_fallback.py`, `app/__init__.py`
