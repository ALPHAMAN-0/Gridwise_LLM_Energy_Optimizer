# 6. Runtime view

Four scenarios matter most. The first is the normal path. The second is a model
outage. The third is an infeasible strict model. The fourth is the request
deadline. All four are covered by tests, listed in the
[traceability matrix](../requirements/traceability-matrix.md).

## Scenario 1: normal planning request

Every request follows the same stages in the same order.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as main.py
    participant P as pipeline.py
    participant I as interpreter.py
    participant L as llm.py
    participant G as Gemini API
    participant O as optimizer.py
    participant V as validator.py
    C->>M: POST optimize-energy with scenario JSON
    M->>M: Parse and validate request model
    M->>P: run request
    P->>I: interpret notes
    I->>L: generate JSON with schema
    L->>G: generateContent with key in header
    G-->>L: candidate JSON text
    L-->>I: parsed object
    I->>I: normalize and guardrail each item
    P->>O: solve strict LP with constraints
    O-->>P: optimal plan
    P->>V: replay plan against constraints
    V-->>P: valid
    P-->>M: interpretation, plan and totals
    M-->>C: HTTP 200 with response JSON
```

Notes on this flow:

- The solver runs in a worker thread, so the event loop stays free.
- Totals are recomputed from the emitted hourly rows, not from the solver objective.
- A repeated set of notes with the same battery capacity skips the model call.

## Scenario 2: model unavailable

The model client raises an error when no key is set, when every model and key
fails, or when the time budget runs out. The interpreter then reports every note
as `no_op` with an explanation. The solver still plans the day, using only the
physical battery and energy rules. The response is HTTP 200.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as pipeline.py
    participant I as interpreter.py
    participant L as llm.py
    participant O as optimizer.py
    C->>P: planning request
    P->>I: interpret notes
    I->>L: generate JSON
    L-->>I: LLMError, no key or all attempts failed
    I-->>P: one no_op per note with unavailable explanation
    P->>O: solve strict LP with no extra directives
    O-->>P: optimal plan
    P-->>C: HTTP 200 with valid plan
```

Failed interpretations are not cached, so the next request tries the model again.

## Scenario 3: strict model infeasible

If an interpreted directive makes the strict LP infeasible, the pipeline solves an
elastic version. Grid caps and reserves above the base minimum get penalized
slack. Physical rules stay hard. The elastic plan must pass replay against the
physical rules, or the pipeline falls back.

```mermaid
sequenceDiagram
    participant P as pipeline.py
    participant D as directives.py
    participant O as optimizer.py
    participant V as validator.py
    P->>D: build constraints from directives
    D-->>P: five constraint arrays
    P->>O: solve strict LP
    O-->>P: infeasible
    P->>O: solve elastic LP
    O-->>P: optimal with slack
    P->>D: build physical constraints without caps and reserves
    D-->>P: physical arrays
    P->>V: replay elastic plan
    V-->>P: valid
    P-->>P: tier is elastic
```

## Scenario 4: request deadline

The HTTP layer wraps the pipeline in a 25 second timeout. The judge fails a
request at 30 seconds. On timeout, the service builds an emergency plan with no
model and no solver. The response is still HTTP 200 with a valid fallback plan.

```mermaid
sequenceDiagram
    participant C as Client
    participant M as main.py
    participant P as pipeline.py
    C->>M: POST optimize-energy
    M->>P: run request with 25 second timeout
    Note over P: interpretation or solver is still running
    M->>M: timeout reached
    M->>P: emergency plan with no model and no solver
    M-->>C: HTTP 200 with fallback plan
```

The solver thread cannot be cancelled. It stops on its own at the 5 second solver
limit. See [section 11](11-risks-and-technical-debt.md).

## Error responses

| Situation | Status | Body |
|-----------|--------|------|
| Body is not valid JSON, or a field is missing, mistyped or out of range | 400 | Error code `invalid_request` and one short detail line |
| Well-formed input whose battery can never be valid | 422 | Error code `unprocessable_scenario` and one short detail line |
| Any other unexpected error | 500 | Error code `internal_error` only |

The response never echoes the request body or a stack trace.
