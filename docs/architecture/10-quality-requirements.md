# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of GridWise"] --> A["Correctness"]
    Q --> B["Availability of a valid answer"]
    Q --> C["Performance"]
    Q --> D["Security"]
    Q --> E["Maintainability"]
    A --> A1["Plan obeys every energy and battery rule"]
    A --> A2["Cost matches the reference optimum"]
    A --> A3["Directives interpreted as written"]
    B --> B1["HTTP 200 with a valid plan when the model fails"]
    B --> B2["Controlled 400, 422 and 500 responses"]
    C --> C1["Answer before the 25 second deadline"]
    C --> C2["Solver finishes within 5 seconds"]
    D --> D1["Key never in URL, log or response"]
    D --> D2["No secret in the repository"]
    E --> E1["Automated tests for each module"]
    E --> E2["Decisions recorded as ADRs"]
```

## Quality scenarios

| ID | Attribute | Scenario | Measure or expected result | Evidence |
|----|-----------|----------|----------------------------|----------|
| QS-01 | Correctness | A public sample is planned by the LP under each available solver | Cost within 0.01 of the reference, plan passes replay at a tight tolerance | `tests/test_optimizer_samples.py` (test_matches_reference_cost) |
| QS-02 | Correctness | A plan is replayed against the rules before it leaves the service | No energy, battery, window or grid cap violation | `app/validator.py`, `tests/test_api.py` (test_full_response_matches_reference) |
| QS-03 | Correctness | Directives that are zero or overlap are applied as written | A zero solar factor and a no-discharge hour are binding, overlapping reductions never loosen | `tests/test_optimizer_samples.py` (test_zero_valued_directives_are_binding, test_overlapping_solar_reductions_never_loosen) |
| QS-04 | Availability | The model is unreachable or returns bad output | HTTP 200, every affected note is `no_op`, plan still produced | `tests/test_interpreter.py` (test_llm_error_gives_all_no_op_and_is_not_cached), `tests/test_api.py` (test_interpreter_crash_still_returns_a_valid_plan) |
| QS-05 | Availability | The strict LP is infeasible because a directive is too strict | Elastic plan that violates the fewest kWh, physical rules kept | `tests/test_optimizer_samples.py` (test_infeasible_strict_model_gets_minimal_violation_plan) |
| QS-06 | Performance | A hung model call | Request ends at the deadline with HTTP 200 | `tests/test_interpreter.py` (test_llm_hung_upstream_is_cut_off_at_the_deadline, test_llm_never_starts_a_call_past_the_deadline) |
| QS-07 | Performance | Live timing on public samples (manual run, local server, live Gemini free tier, 2026-09-18) | p50 1.56 s, p95 1.94 s, max 1.96 s. The LP takes about 30 ms per request. | `README.md` (Measured latency), `scripts/run_samples.py` |
| QS-08 | Security | Logs and errors during a failed model call | No key, URL, header or body in logs or responses | `tests/test_interpreter.py` (test_llm_logs_never_contain_a_key_or_url) |
| QS-09 | Security | Build of the image | No secrets in the image, non-root user | `Dockerfile`, `.dockerignore` |
| QS-10 | Operability | Startup with no key and no working solver | `/health` still answers ok | `app/main.py`, `app/optimizer.py` (manual reading; no automated test) |
| QS-11 | Maintainability | A new directive type or field is added | Guardrails, normalization and the solver tests catch the change | `tests/test_guardrails.py`, `tests/test_normalize.py` |

## Notes on the evidence

- The API tests use the reference interpretations, not a live model. Live
  interpretation quality is checked by `scripts/eval_paraphrases.py` and is not
  part of the automated suite.
- The README reports 24 of 24 on the paraphrase set for the last live run, with a
  p95 of 2.2 seconds. No date is recorded for that run.
- Performance figures are manual measurements. No automated latency test exists.
