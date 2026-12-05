# 5. Building block view

## Level 1: the service

All production code is in the `app/` package. Modules call one another in the
order of the pipeline. `schemas.py` is shared by most modules.

```mermaid
flowchart TD
    Main["HTTP layer: main.py"] --> Pipe["Pipeline: pipeline.py"]
    Main --> Schemas["Models: schemas.py"]
    Pipe --> Interp["Interpreter: interpreter.py"]
    Interp --> LLM["Model client: llm.py"]
    Interp --> Guard["Guardrails: guardrails.py"]
    LLM --> Config["Settings: config.py"]
    Interp --> Config
    Pipe --> Direc["Constraints: directives.py"]
    Pipe --> Opt["Optimizer: optimizer.py"]
    Pipe --> Val["Replay validator: validator.py"]
    Pipe --> Fallback["Fallback plan: fallback.py"]
    Opt --> Direc
    Guard --> Schemas
    Direc --> Schemas
    Opt --> Schemas
    Val --> Schemas
    Rule["Rule-based reader: rule_fallback.py (not called at runtime)"] -.-> Interp
```

The dotted edge marks a relationship that does not exist in the runtime code. The
module `rule_fallback.py` is imported only by its test file. See
[section 11](11-risks-and-technical-debt.md).

## Level 1 table

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| HTTP layer | Routes, startup and shutdown, error mapping to 400, 422 and 500, the 25 second deadline | `app/main.py` |
| Models | Pydantic request and response models, the directive whitelist and key sets, the 0.01 tolerance, the constraint arrays | `app/schemas.py` |
| Pipeline | Orders the stages, picks the planning tier, builds totals and the summary, makes the emergency plan | `app/pipeline.py` |
| Interpreter | Prompt and response schema, the one model call, normalization, the one re-ask, the cache | `app/interpreter.py` |
| Model client | Gemini REST calls, model cascade, key rotation, timeouts, global budget, concurrency limit | `app/llm.py` |
| Guardrails | Validates each interpreted entry, demotes invalid entries to `no_op` | `app/guardrails.py` |
| Constraints | Folds directives into five 24-value arrays | `app/directives.py` |
| Optimizer | Builds and solves the LP, warm-up solver choice, post-solve plan | `app/optimizer.py` |
| Replay validator | Independent hour-by-hour check of a plan, recomputes totals | `app/validator.py` |
| Fallback plan | Solar first, grid for the rest, battery idle | `app/fallback.py` |
| Settings | Reads environment variables once, loads a local env file if present, masks keys in the representation | `app/config.py` |
| Rule-based reader | Regex reader for degraded mode. Tested, but not wired into the runtime. | `app/rule_fallback.py` |
| Package marker | Empty file that marks `app` as a package | `app/__init__.py` |

## Level 2: interpretation and planning internals

The two blocks with the most internal structure are the interpreter and the
optimizer.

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

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Prompt and schema | Rules, examples and the JSON schema sent with each call | `app/interpreter.py` |
| Normalization | End-exclusive hour expansion, midnight wrap, percent arithmetic, percent of capacity to kWh | `app/interpreter.py` |
| Cache | Least-recently-used cache of validated results, capped by the cache size setting | `app/interpreter.py` |
| Cascade | Tries each model, then each key, inside the time budget. Remembers models that returned 404. | `app/llm.py` |
| Solver tiers | Candidate order CBC, HiGHS, then a system CBC. Warm-up picks the first that works. | `app/optimizer.py` |
| Post-solve | Keeps only the net battery flow, then recomputes grid and solar in closed form, then rounds to 6 decimals | `app/optimizer.py` |
