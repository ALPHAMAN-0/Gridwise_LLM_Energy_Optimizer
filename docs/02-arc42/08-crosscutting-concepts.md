# 8. Crosscutting concepts

This section describes the concepts that span several modules: validation, errors, logging, configuration,
secrets, persistence, concurrency and numerical handling.

## Authentication and authorization

Not applicable as a feature: the code has no authentication, and the planning endpoint and the health
endpoint are public. The problem statement describes no credentials for these endpoints. The only
credential the service holds is the outbound Gemini key. See [section 11](11-risks-and-technical-debt.md),
risk R-02, for the cost risk that this creates.

## Input validation

- Pydantic v2 models in `app/schemas.py` validate the body. Number fields use strict types, so a string
  is not accepted where a number is required.
- NaN and infinite values are rejected.
- The 24 hours must be exactly 0 through 23, each once, in any order.
- Notes must be 1 to 3 items, and none may be blank.
- The battery must satisfy minimum level at most the starting level, and starting level at most capacity.
  A violation returns HTTP 422.
- The body is parsed as JSON whatever the Content-Type header says.
- Model output is untrusted. It goes through normalization and then `app/guardrails.py`. That module
  checks the type, the range, the exact key set and the applies flag. It never raises.
- The guardrails cap each explanation at 300 characters on a single line.
- Each note is cut to 1,200 characters before it is sent to the model.

## Error handling

| Layer | Behaviour |
|-------|-----------|
| Request parsing | Validation errors become HTTP 400, or 422 for the battery rule. The detail is one short line. |
| Note interpreter | Never raises. Any failure becomes one `no_op` per note with an explanation. |
| Gemini client | Every failed attempt moves on to the next key. A 404 moves on to the next model. Response bodies are never logged. |
| Request pipeline | Each planning tier catches solver errors and moves to the next tier. A planner crash returns the fallback plan. |
| HTTP layer | A catch-all handler returns HTTP 500 with the code `internal_error` and no trace. A deadline returns the emergency plan. |

## Logging

- Standard library `logging`, configured in `app/main.py` with one line format that includes the time, the
  level and the logger name.
- The log level comes from the `LOG_LEVEL` setting.
- The HTTP client library's request logs are silenced, because they could show URLs.
- Model log lines carry the model name, the key's index, the HTTP status, the elapsed time and the
  exception class name. They never carry a key, a URL, a header or a body.
- Pipeline log lines carry the scenario identifier, the counts, the tier used and the timings.

## Configuration

- All settings are read once in `app/config.py` and cached for the process.
- Sources in order of precedence: real environment variables, then a local env file in the repository
  root when one exists. Real variables always win.
- Lists are split on commas, cleaned of quotes and whitespace, and de-duplicated.
- Numbers outside their allowed range fall back to the default. Startup never fails on configuration.
- The settings representation shows only the count of keys, never the values.

## Secrets

- The Gemini key is sent only in the `x-goog-api-key` request header.
- It never appears in a URL, a query string, a log line, an error response or the settings representation.
- The repository holds only the variable names, in `.env.example`, with empty values.
- The Docker build excludes env files (`.dockerignore`), and the image holds no secrets.
- On Render, the key is a dashboard secret.
- The `.gitignore` file allows `.env.example` but has no rule for `.env`. See [section 11](11-risks-and-technical-debt.md), R-01.

## Persistence

No database and no files are written at runtime. The only persistent state is the in-memory cache of
validated interpretations, keyed by a hash of the notes and the battery capacity. The cache is lost on
restart, and it is not shared between instances. Its size is limited by `CACHE_SIZE`, and the oldest
entries are evicted first. Failed interpretations are never cached.

## Concurrency

- Model calls share one HTTP connection pool, sized from `LLM_MAX_CONCURRENCY`. A semaphore caps the
  number of calls in flight across requests.
- The LP solve runs in a worker thread, so the event loop stays free. Each solve creates its own solver
  object, because solves can run side by side.
- The solver has a time limit of 5 seconds per solve.
- The server runs one worker process, so the cache and the solver state are shared inside that process only.

## Numerical handling

- The LP uses continuous variables. Values are rounded to 6 decimal places.
- The battery flow is the only quantity taken from the solver. Grid and solar amounts are then computed in
  closed form, so the balance and battery equations hold in the emitted numbers.
- Totals are recomputed from the returned rows.
- Percent arithmetic is exact for whole percentages. For example, an 80 percent reduction becomes a factor
  of 0.2.
- A bare fraction between 0 and 1 for a percentage is read as that share of 100 (`_as_percent`).

## Internationalization

Not applicable: the prompt, the explanations and the responses are in English, and the code has no
translation layer. The code and tests do not address notes written in other languages.

## Testing approach

- Unit tests cover normalization, guardrails, the model client, configuration and the rule-based reader.
- API tests call the endpoints and stub the interpreter with the reference answers from the public sample
  pack.
- Solver tests check the public samples under each available solver, random perturbations of the samples,
  and the directive edge cases.
- The model is never called by the pytest suite. Live checks are manual scripts (`scripts/`).

**Evidence:** `app/schemas.py`, `app/guardrails.py`, `app/interpreter.py`, `app/llm.py`, `app/main.py`, `app/config.py`, `app/optimizer.py`, `app/validator.py`, `.gitignore`, `.dockerignore`, `.env.example`, `tests/`, `scripts/`
