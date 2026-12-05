# C4 Level 3: Component, inside the API Service

This diagram zooms into the API Service. It is for developers who change the code. The request flows
from the HTTP Routes through the Request Pipeline. Each planning stage is one component. The Gemini Client
and the CBC Solver are the two outward calls.

## API Service

```mermaid
flowchart TB
    client["<b>API Client</b><br/>[External System]"]
    gemini["<b>Gemini API</b><br/>[External System]"]
    cbc["<b>CBC Solver</b><br/>[Container: subprocess]"]

    subgraph apiBoundary ["API Service [Container: Python 3.13, FastAPI]"]
        routes["<b>HTTP Routes</b><br/>[Component: FastAPI]<br/>Serves the two endpoints and maps errors to 400, 422 and 500"]
        pipe["<b>Request Pipeline</b><br/>[Component: Python]<br/>Runs interpret, plan, replay and the fallback tiers"]
        interp["<b>Note Interpreter</b><br/>[Component: Python]<br/>Builds the prompt, normalizes the reading and runs the one re-ask"]
        cache["<b>Interpretation Cache</b><br/>[Component: in-memory LRU]<br/>Keeps validated readings by notes and battery capacity"]
        llm["<b>Gemini Client</b><br/>[Component: httpx]<br/>Tries models and keys in order inside the time budget"]
        guard["<b>Guardrails</b><br/>[Component: Python]<br/>Checks every entry and turns invalid ones into no_op"]
        constr["<b>Constraint Builder</b><br/>[Component: Python]<br/>Folds the directives into five 24-value arrays"]
        lp["<b>LP Optimizer</b><br/>[Component: PuLP and highspy]<br/>Solves the strict and elastic LP and builds the hourly plan"]
        val["<b>Replay Validator</b><br/>[Component: Python]<br/>Replays a plan hour by hour against the rules"]
        fb["<b>Fallback Planner</b><br/>[Component: Python]<br/>Solar first, grid for the rest, battery idle"]
        cfg["<b>Settings</b><br/>[Component: dataclass]<br/>Reads environment variables once"]
        models["<b>Data Models</b><br/>[Component: Pydantic v2]<br/>Request, response and constraint shapes"]
    end

    client -->|"Posts scenarios using<br/>[HTTP, JSON]"| routes
    routes -->|"Validates bodies against"| models
    routes -->|"Runs each request with a 25 second deadline"| pipe
    pipe -->|"Interprets the notes through"| interp
    pipe -->|"Builds constraints with"| constr
    pipe -->|"Solves the strict and elastic tiers with"| lp
    pipe -->|"Replays the chosen plan with"| val
    pipe -->|"Falls back to"| fb
    interp -->|"Reads and writes validated readings in"| cache
    interp -->|"Checks each entry with"| guard
    interp -->|"Requests the JSON reading using<br/>[HTTPS, JSON]"| llm
    llm -->|"Calls generateContent using<br/>[HTTPS, JSON]"| gemini
    lp -->|"Solves each LP using<br/>[subprocess]"| cbc
    llm -->|"Reads keys, models and budgets from"| cfg
    interp -->|"Reads the cache size from"| cfg

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class client,gemini c4external
    class cbc c4container
    class routes,pipe,interp,cache,llm,guard,constr,lp,val,fb,cfg,models c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Source path | Responsibility |
|---------|------|-------------|----------------|
| HTTP Routes | Component | `app/main.py` | Serves `GET /health`, `GET /` and `POST /optimize-energy`, and applies the 25 second deadline |
| Request Pipeline | Component | `app/pipeline.py` | Orders the stages and picks the planning tier (lp, elastic or fallback) |
| Note Interpreter | Component | `app/interpreter.py` | One model call per request, normalization of the reading, one re-ask |
| Interpretation Cache | Component | `app/interpreter.py` | Least-recently-used cache of validated readings, keyed by notes and capacity |
| Gemini Client | Component | `app/llm.py` | Gemini REST calls, model and key cascade, timeouts, concurrency limit |
| Guardrails | Component | `app/guardrails.py` | Checks each entry for type, range and exact key set |
| Constraint Builder | Component | `app/directives.py` | Folds the validated directives into five 24-value arrays |
| LP Optimizer | Component | `app/optimizer.py` | Builds the LP, solves it with CBC or HiGHS, derives the hourly plan |
| Replay Validator | Component | `app/validator.py` | Independent hour-by-hour check of a plan, with totals |
| Fallback Planner | Component | `app/fallback.py` | Plan that cannot fail: solar first, grid for the rest, battery idle |
| Settings | Component | `app/config.py` | Environment variables read once, with defaults for bad values |
| Data Models | Component | `app/schemas.py` | Pydantic request and response models and the directive whitelist |
| CBC Solver | Container | bundled with PuLP | Solves the LP as a subprocess (see [Container](02-container.md)) |

The file `app/rule_fallback.py` (a regex reader) is not drawn. No runtime path calls it. It is covered
by its own tests only (see [arc42 §5](../02-arc42/05-building-block-view.md)).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| API Client | HTTP Routes | Posts scenarios | HTTP, JSON |
| HTTP Routes | Data Models | Validates request bodies | Pydantic v2 |
| HTTP Routes | Request Pipeline | Runs the planning request with a 25 second deadline | Python call |
| Request Pipeline | Note Interpreter | Interprets the notes | Python call |
| Request Pipeline | Constraint Builder | Builds the constraint arrays | Python call |
| Request Pipeline | LP Optimizer | Solves the strict tier, then the elastic tier if needed | Python call, worker thread |
| Request Pipeline | Replay Validator | Replays the chosen plan | Python call |
| Request Pipeline | Fallback Planner | Builds the fallback plan | Python call |
| Note Interpreter | Interpretation Cache | Reads and writes validated readings | In-process dictionary |
| Note Interpreter | Guardrails | Checks each normalized entry | Python call |
| Note Interpreter | Gemini Client | Requests the JSON reading | Python call |
| Gemini Client | Gemini API | Calls `generateContent` | HTTPS, JSON, `x-goog-api-key` header |
| Gemini Client | Settings | Reads keys, models and budgets | Python call |
| Note Interpreter | Settings | Reads the cache size | Python call |
| LP Optimizer | CBC Solver | Solves each LP, with a 5 second limit | subprocess |

## Notes

* Routes and the pipeline do not call the model or the solver directly. The Note Interpreter and the LP
  Optimizer do.
* The Replay Validator imports nothing from the LP Optimizer, so it checks the plan independently.

**Evidence:** `app/main.py`, `app/pipeline.py`, `app/interpreter.py`, `app/llm.py`, `app/guardrails.py`, `app/directives.py`, `app/optimizer.py`, `app/validator.py`, `app/fallback.py`, `app/config.py`, `app/schemas.py`
