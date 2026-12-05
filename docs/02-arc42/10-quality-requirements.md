# 10. Quality requirements

This section gives the quality tree and the scenarios that test each quality. The requirement IDs link to
the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart TD
    Q["Quality of GridWise"] --> A["Functional suitability"]
    Q --> B["Reliability"]
    Q --> C["Performance efficiency"]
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

Each scenario is written as source, stimulus and response. The measure is a real figure only where the
repository states one. Otherwise it reads `Target not defined`.

| ID | Quality | Scenario | Measure or expected result | Related requirement |
|----|---------|----------|----------------------------|---------------------|
| QS-01 | Functional suitability | A public sample is planned by the LP under each available solver | Cost within 0.01 of the reference, and the plan passes replay at a tight tolerance. Evidence: `tests/test_optimizer_samples.py` (`test_matches_reference_cost`). | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-12 |
| QS-02 | Functional suitability | A plan is replayed against the rules before it leaves the service | No energy, battery, window or grid cap violation. Evidence: `app/validator.py`, `tests/test_api.py` (`test_full_response_matches_reference`). | FR-13 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-03 | Functional suitability | Directives that are zero or overlap are applied as written | A zero solar factor and a no-discharge hour are binding. Overlapping reductions never loosen. Evidence: `tests/test_optimizer_samples.py` (`test_zero_valued_directives_are_binding`, `test_overlapping_solar_reductions_never_loosen`). | FR-11 |
| QS-04 | Reliability | The model is unreachable or returns bad output | HTTP 200, every affected note is `no_op`, and a plan is still produced. Evidence: `tests/test_interpreter.py` (`test_llm_error_gives_all_no_op_and_is_not_cached`), `tests/test_api.py` (`test_interpreter_crash_still_returns_a_valid_plan`). | FR-20 |
| QS-05 | Reliability | The strict LP is infeasible because a directive is too strict | An elastic plan that violates the fewest kWh, with physical rules kept. Evidence: `tests/test_optimizer_samples.py` (`test_infeasible_strict_model_gets_minimal_violation_plan`). | FR-15 |
| QS-06 | Performance efficiency | A hung model call | The request ends at the deadline with HTTP 200. Evidence: `tests/test_interpreter.py` (`test_llm_hung_upstream_is_cut_off_at_the_deadline`, `test_llm_never_starts_a_call_past_the_deadline`). | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Performance efficiency | Live timing on the public samples (manual run, local server, live Gemini free tier, 2026-09-18) | p50 1.56 s, p95 1.94 s, max 1.96 s. The LP takes about 30 ms per request. Figures are manual measurements. Evidence: `README.md` (Measured latency), `scripts/run_samples.py`. | NFR-01 |
| QS-08 | Security | Logs and errors during a failed model call | No key, URL, header or body in logs or responses. Evidence: `tests/test_interpreter.py` (`test_llm_logs_never_contain_a_key_or_url`). | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-09 | Security | Build of the image | No secrets in the image, and a non-root user. Evidence: `Dockerfile`, `.dockerignore`. | NFR-06 |
| QS-10 | Reliability | Startup with no key and no working solver | `/health` still answers ok. Evidence: `app/main.py`, `app/optimizer.py` (manual reading; no automated test). | NFR-09 |
| QS-11 | Maintainability | A new directive type or field is added | The guardrails, the normalization and the solver tests catch the change. Evidence: `tests/test_guardrails.py`, `tests/test_normalize.py`. | FR-05, FR-07 |

## Notes on the evidence

- The API tests use the reference interpretations, not a live model. Live interpretation quality is checked
  by `scripts/eval_paraphrases.py`, which is not part of the automated suite.
- The README reports 24 of 24 on the paraphrase set for the last live run, with a p95 of 2.2 seconds. The
  README gives no date for that run.
- Performance figures are manual measurements. No automated latency test exists.

**Evidence:** `tests/`, `scripts/`, `README.md`, `Dockerfile`, `.dockerignore`, `app/main.py`, `app/optimizer.py`, `app/validator.py`
