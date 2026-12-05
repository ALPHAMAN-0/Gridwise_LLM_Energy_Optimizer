---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Use Google Gemini with an ordered model and key cascade under a fixed time budget

## Context and Problem Statement

The interpreter needs a hosted language model that returns structured JSON. The service runs on free tiers. Free-tier keys have per-minute and per-day limits, and keys created in the same Google Cloud project share one quota (README, `.env.example`). Models sometimes answer 429 or 503, or hang, which the README records from measurements on the free tier. The judge fails any request at 30 seconds. Which provider and which failure handling should the service use?

## Decision Drivers

* Structured JSON output from the model
* Availability on a free tier
* A hard wall-clock budget per request
* Secrets that never appear in URLs, logs or responses

## Considered Options

* Google Gemini through a REST call, with an ordered model cascade and key rotation under one time budget
* One model and one key
* Another hosted language model provider (not evaluated in the repository)
* A self-hosted local model (not evaluated in the repository)

## Decision Outcome

Chosen option: "Google Gemini through a REST call, with an ordered model cascade and key rotation under one time budget", because the free tier covers the service, each model family has its own rate-limit bucket, and one shared budget keeps the answer inside the judge limit.

The service calls the Gemini `generateContent` endpoint. It tries the models in the order of `GEMINI_MODELS`, and rotates through the keys in `GEMINI_API_KEYS`. Each call has a 7 second timeout. All attempts in one request share one budget of 18 seconds (14 seconds in `render.yaml`). A 404 removes a model from the cascade for the rest of the process. A rejected thinking configuration retries the same model without it. The key is sent only in the `x-goog-api-key` header.

### Consequences

* Good, because one model family's outage or quota limit falls through to the next model, and one key's failure falls through to the next key.
* Good, because the total model time is bounded, so a slow answer cannot exceed the judge limit.
* Bad, because the default cascade includes preview model identifiers that the provider may withdraw (arc42 §11, R-08).
* Bad, because keys from one Google Cloud project share one quota, so extra keys help only when they come from different projects.

### Confirmation

`app/config.py` holds the defaults (`DEFAULT_GEMINI_MODELS`, `DEFAULT_LLM_TOTAL_BUDGET_S`). `app/llm.py` implements the cascade (`generate_json`, `_attempt`). `tests/test_interpreter.py` checks the fall-through (`test_llm_retryable_status_moves_to_next_key_then_next_model`), the 404 handling (`test_llm_404_skips_straight_to_the_next_model_and_is_remembered`) and the deadline (`test_llm_never_starts_a_call_past_the_deadline`).

## Pros and Cons of the Options

### One model and one key

* Good, because it is the simplest configuration.
* Bad, because one 429 or 503 response leaves the request with no interpretation.
* Bad, because a single preview model could be withdrawn with no fallback (inferred).

### Another hosted language model provider

* Neutral, because the repository does not record an evaluation of other providers (inferred).

### A self-hosted local model

* Neutral, because the repository does not record an evaluation of a local model (inferred).
* Bad, because a local model would need a runtime inside the 512 MB free instance (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app/llm.py`, `app/config.py`, `render.yaml`, `.env.example`, `README.md` (Configuration and the model cascade section). The date is the first commit that added `app/llm.py` (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed. The interpretation design is in [ADR-0004](0004-llm-as-intermediate-form-interpreter.md).
