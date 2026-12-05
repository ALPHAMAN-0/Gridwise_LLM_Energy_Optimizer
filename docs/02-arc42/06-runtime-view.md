# 6. Runtime view

This section shows the scenarios that matter most at run time: the normal request, a model outage, an
infeasible strict model and the request deadline. Each is covered by tests listed in the
[traceability matrix](../05-rtm/README.md). The participant names are the component names of
[C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: normal planning request

Every request follows the same stages in the same order.

```mermaid
sequenceDiagram
    participant C as API Client
    participant R as HTTP Routes
    participant P as Request Pipeline
    participant I as Note Interpreter
    participant L as Gemini Client
    participant G as Gemini API
    participant O as LP Optimizer
    participant V as Replay Validator
    C->>R: POST /optimize-energy with scenario JSON
    R->>R: Parse and validate the request model
    R->>P: run the request
    P->>I: interpret the notes
    I->>L: generate JSON with the response schema
    L->>G: generateContent with the key in a header
    G-->>L: candidate JSON text
    L-->>I: parsed object
    I->>I: normalize and check each item
    P->>O: solve the strict LP with the constraints
    O-->>P: optimal plan
    P->>V: replay the plan against the constraints
    V-->>P: valid
    P-->>R: interpretation, plan and totals
    R-->>C: HTTP 200 with the response JSON
```

Notes on this flow:

- The solver runs in a worker thread, so the event loop stays free.
- Totals are recomputed from the emitted hourly rows, not from the solver objective.
- A repeated set of notes with the same battery capacity skips the model call (cache hit).
- If the first answer fails the guardrails, the interpreter makes one re-ask with the problems listed,
  while the request budget still has at least 5 seconds left.

## Scenario 2: model unavailable

The model client raises an error when no key is set, when every model and key fails, or when the time
budget runs out. The interpreter then reports every note as `no_op` with an explanation. The solver still
plans the day, using only the physical battery and energy rules. The response is HTTP 200.

```mermaid
sequenceDiagram
    participant C as API Client
    participant P as Request Pipeline
    participant I as Note Interpreter
    participant L as Gemini Client
    participant O as LP Optimizer
    C->>P: planning request
    P->>I: interpret the notes
    I->>L: generate JSON
    L-->>I: LLMError, no key or all attempts failed
    I-->>P: one no_op per note with the unavailable explanation
    P->>O: solve the strict LP with no extra directives
    O-->>P: optimal plan
    P-->>C: HTTP 200 with a valid plan
```

Failed interpretations are not cached, so the next request tries the model again.

## Scenario 3: strict model infeasible

If an interpreted directive makes the strict LP infeasible, the pipeline solves an elastic version. Grid
caps and reserves above the base minimum get penalized slack. Physical rules stay hard. The elastic plan
must pass replay against the physical rules, or the pipeline falls back.

```mermaid
sequenceDiagram
    participant P as Request Pipeline
    participant C as Constraint Builder
    participant O as LP Optimizer
    participant V as Replay Validator
    P->>C: build constraints from the directives
    C-->>P: five constraint arrays
    P->>O: solve the strict LP
    O-->>P: infeasible
    P->>O: solve the elastic LP
    O-->>P: optimal with slack
    P->>C: build physical constraints without caps and reserves
    C-->>P: physical arrays
    P->>V: replay the elastic plan
    V-->>P: valid
    P-->>P: tier is elastic
```

## Scenario 4: request deadline

The HTTP layer wraps the pipeline in a 25 second timeout. The judge fails a request at 30 seconds. On
timeout, the service builds an emergency plan with no model and no solver. The response is still HTTP 200
with a valid fallback plan.

```mermaid
sequenceDiagram
    participant C as API Client
    participant R as HTTP Routes
    participant P as Request Pipeline
    C->>R: POST /optimize-energy
    R->>P: run the request with a 25 second timeout
    Note over P: interpretation or solver is still running
    R->>R: timeout reached
    R->>P: emergency plan with no model and no solver
    R-->>C: HTTP 200 with the fallback plan
```

The solver thread cannot be cancelled. It stops on its own at the 5 second solver limit. See
[section 11](11-risks-and-technical-debt.md), risk R-11.

## Error responses

| Situation | Status | Body |
|-----------|--------|------|
| Body is not valid JSON, or a field is missing, mistyped or out of range, or the note count is not 1 to 3 | 400 | Error code `invalid_request` and one short detail line |
| Well-formed input whose battery can never be valid | 422 | Error code `unprocessable_scenario` and one short detail line |
| Any other unexpected error | 500 | Error code `internal_error` only |

The response never echoes the request body or a stack trace.

**Evidence:** `app/main.py`, `app/pipeline.py`, `app/interpreter.py`, `app/llm.py`, `app/optimizer.py`, `app/validator.py`, `app/schemas.py`
