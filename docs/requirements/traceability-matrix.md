# Requirements traceability matrix

Reconstructed from the code on 2026-12-05.

## 1. Sources and legend

**Where the requirements come from.** Three kinds of source are used:

- The preliminary problem statement, in the repository at
  `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf`.
  Section numbers below refer to that document.
- `README.md`, which states the design, the limits and the configuration.
- Inferred from code. Used where a module docstring or a test describes a behaviour
  that no document states.

**Columns.** Design links point to the arc42 sections and ADRs. Implementation lists
the source files. Verification lists the test file and the test names in
parentheses. A row that has only CI or manual checks says so.

**Status legend.**

| Status | Meaning |
|--------|---------|
| Implemented | The behaviour is in the code, and the verification named in the row covers it |
| Partial | The behaviour is in the code, but a part of it is missing or not connected |
| Not implemented | Described in a document or docstring, but missing from the code |
| Unverified | The code exists, but static reading cannot show that it works. Needs a live run. |

Note on the tests: the API and interpreter tests stub the language model. They
check the service's handling of model output, not the model's answers.

## 2. Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Expose a health endpoint at GET /health that returns status ok | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06 | [§3](../architecture/03-context-and-scope.md) | `app/main.py` | `tests/test_api.py` (test_health_and_root) | Implemented |
| FR-02 | Accept a 24-hour scenario on POST /optimize-energy and return interpretation and hourly plan | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06 | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) | `app/main.py`, `app/pipeline.py`, `app/schemas.py` | `tests/test_api.py` (test_full_response_matches_reference) | Implemented |
| FR-03 | Return exactly one directive_interpretation entry per operator note, in note_index order | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_output_is_ordered_by_note_index_regardless_of_input_order, test_missing_note_becomes_safe_no_op) | Implemented |
| FR-04 | Interpret operator notes with a Gemini model, in one call per request | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §02 (LLM requirement) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py`, `app/llm.py` | `tests/test_interpreter.py` (test_happy_path_normalizes_and_orders, test_llm_request_shape_and_key_stays_out_of_the_url). The model is stubbed. | Implemented |
| FR-05 | Accept only the six directive types, and report anything else as no_op | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §04.1 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/schemas.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_unknown_directive_type) | Implemented |
| FR-06 | Report an irrelevant note with applies false, directive_type no_op and structured_adjustment null | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `app/guardrails.py`, `app/interpreter.py` | `tests/test_guardrails.py` (test_applies_is_forced_from_the_type) | Implemented |
| FR-07 | Give each directive a structured_adjustment with exactly the key set its type requires | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §04.1 | [§8](../architecture/08-crosscutting-concepts.md) | `app/schemas.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_adjustment_key_set_must_be_exact), `tests/test_normalize.py` (test_exact_key_sets_for_every_type) | Implemented |
| FR-08 | Treat time windows as whole hours, with start included and end excluded, and let them wrap past midnight | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§8](../architecture/08-crosscutting-concepts.md) | `app/interpreter.py` | `tests/test_normalize.py` (test_window_end_is_exclusive, test_window_wraps_past_midnight) | Implemented |
| FR-09 | Apply a solar reduction as a remaining factor, so an 80 percent reduction gives 0.2 | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 and §04.2 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py`, `app/directives.py` | `tests/test_normalize.py` (test_eighty_percent_reduction_is_exactly_point_two) | Implemented |
| FR-10 | Convert a percent-of-capacity battery reserve to kWh, using the capacity in the request | `README.md` (Why this split) | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py` | `tests/test_normalize.py` (test_percent_reserve_uses_this_battery) | Implemented |
| FR-11 | Apply reserve, no-charge, no-discharge and grid-cap directives as hard LP constraints | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.3 | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-linear-programming-optimizer.md) | `app/directives.py`, `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost, test_zero_valued_directives_are_binding). The public samples contain reserve, no-charge, no-discharge and grid-cap directives. | Implemented |
| FR-12 | Minimize total grid cost over 24 hours, subject to all energy and battery rules | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.2 | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-linear-programming-optimizer.md) | `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost) | Implemented |
| FR-13 | Replay each plan with an independent validator before returning it | `README.md` (Architecture, stage 7) | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) | `app/validator.py`, `app/pipeline.py` | `tests/test_optimizer_samples.py` (test_decimal_fuzz_stays_valid_and_beats_fallback), `tests/test_api.py` (test_full_response_matches_reference). The replay runs on each optimal LP plan and on the elastic plan. The fallback plan is not replayed. A failed replay in both tiers still returns the LP plan (see Gaps). | Partial |
| FR-14 | Recompute total_grid_kwh, total_cost_bdt and peak_grid_kwh from the returned hourly plan | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.2 and `README.md` | [§5](../architecture/05-building-block-view.md) | `app/validator.py` (totals), `app/pipeline.py` | `tests/test_api.py` (test_full_response_matches_reference) | Implemented |
| FR-15 | When the strict LP is infeasible, solve an elastic LP that violates the fewest kWh, and never drop a directive | `README.md` (Optimization method) | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) | `app/optimizer.py`, `app/pipeline.py` | `tests/test_optimizer_samples.py` (test_infeasible_strict_model_gets_minimal_violation_plan), `tests/test_api.py` (test_over_strict_interpretation_never_ignores_the_directive_entirely) | Implemented |
| FR-16 | Return HTTP 400 for malformed or structurally invalid requests, and HTTP 422 for an impossible battery state | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06.1 | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `app/main.py`, `app/schemas.py` | `tests/test_api.py` (test_structurally_invalid_requests_get_400, test_impossible_battery_state_gets_422) | Implemented |
| FR-17 | Return a controlled HTTP 500 with no stack trace on an unexpected error | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06.1 | [§8](../architecture/08-crosscutting-concepts.md) | `app/main.py` | `tests/test_api.py` (test_unhandled_error_is_a_controlled_500) | Implemented |
| FR-18 | Parse the body as JSON whatever the Content-Type header says, and accept unordered hours and extra fields | `README.md` (API reference) | [§6](../architecture/06-runtime-view.md) | `app/main.py`, `app/schemas.py` | `tests/test_api.py` (test_valid_json_is_accepted_whatever_the_content_type, test_extra_fields_and_unordered_hours_are_tolerated) | Implemented |
| FR-19 | Re-ask the model once when its output fails the guardrails, and keep the better answer for each note | `README.md` (Guardrails) | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py` | `tests/test_interpreter.py` (test_reask_repairs_a_bad_first_answer, test_reask_merges_per_note_when_both_answers_are_flawed) | Implemented |
| FR-20 | Return HTTP 200 with a valid plan when the model is unavailable, with every note reported as no_op | `README.md` (Reliability) | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) | `app/interpreter.py`, `app/pipeline.py`, `app/fallback.py` | `tests/test_interpreter.py` (test_llm_error_gives_all_no_op_and_is_not_cached), `tests/test_api.py` (test_interpreter_crash_still_returns_a_valid_plan) | Implemented |
| FR-21 | Cache validated interpretations in memory, keyed by the notes and the battery capacity | `README.md` (Reliability) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-docker-render-single-worker.md) | `app/interpreter.py` | `tests/test_interpreter.py` (test_cache_hit_does_not_call_the_model_again, test_cache_key_includes_notes_and_capacity) | Implemented |
| FR-22 | Read notes with a rule-based reader when every model call has failed | Inferred from code (module docstring of `app/rule_fallback.py`) | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md), [§5](../architecture/05-building-block-view.md) | `app/rule_fallback.py`. The module is not called by `app/interpreter.py` or `app/pipeline.py`. | `tests/test_rule_fallback.py` (test_paraphrase, test_public_case). These tests call the module directly. | Partial |

## 3. Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Answer each request within the 25 second deadline, with model work capped at the total budget (18 seconds by default) and each call at 7 seconds | `README.md` (Reliability) | [§10](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) | `app/main.py`, `app/config.py`, `app/llm.py` | `tests/test_interpreter.py` (test_llm_never_starts_a_call_past_the_deadline, test_llm_hung_upstream_is_cut_off_at_the_deadline). No end-to-end timing test exists. | Implemented |
| NFR-02 | Keep the Gemini key out of URLs, logs and error responses | `README.md` (Secret handling) | [§8](../architecture/08-crosscutting-concepts.md) | `app/llm.py`, `app/config.py` | `tests/test_interpreter.py` (test_llm_logs_never_contain_a_key_or_url) | Implemented |
| NFR-03 | Solve each LP with a 5 second time limit, and fall back from CBC to HiGHS | `README.md` (Optimization method) | [ADR-0003](../adr/0003-linear-programming-optimizer.md) | `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_warm_up_picks_a_solver) | Implemented |
| NFR-04 | Compare kWh and BDT values within a tolerance of 0.01 | `README.md` (File map) and `app/schemas.py` | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) | `app/schemas.py`, `app/validator.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost) | Implemented |
| NFR-05 | Ask the model for deterministic output: temperature 0 and a JSON response schema | `README.md` (Architecture) | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `app/llm.py`, `app/interpreter.py` | `tests/test_interpreter.py` (test_llm_request_shape_and_key_stays_out_of_the_url, test_schema_uses_the_gemini_dialect) | Implemented |
| NFR-06 | Build a Debian slim linux amd64 image that runs as a non-root user and smoke-tests the solver at build time | `README.md` (Run with Docker) | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-docker-render-single-worker.md) | `Dockerfile` | `.github/workflows/image.yml` (CI smoke test only; no unit test) | Implemented |
| NFR-07 | Publish the container image only after a smoke test passes | `README.md` (Deployment notes) | [§7](../architecture/07-deployment-view.md) | `.github/workflows/image.yml` | `.github/workflows/image.yml` (CI smoke test step; no unit test, and the pipeline does not run pytest) | Implemented |
| NFR-08 | Run one uvicorn worker, because the cache and the warm solver live in process memory | `README.md` (Deployment notes) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-docker-render-single-worker.md) | `Dockerfile` | None (no automated test) | Implemented |
| NFR-09 | Start and answer GET /health without an API key, network access or a working solver | `README.md` (Reliability, Startup) | [§7](../architecture/07-deployment-view.md) | `app/main.py`, `app/llm.py`, `app/optimizer.py` | None (no automated test) | Implemented |
| NFR-10 | Never raise from the guardrails on hostile model output | Inferred from code (module docstring of `app/guardrails.py`) | [§8](../architecture/08-crosscutting-concepts.md) | `app/guardrails.py` | `tests/test_guardrails.py` (test_never_raises_on_hostile_input) | Implemented |
| NFR-11 | Keep secrets out of the repository: ignore the local env file, and list only variable names in the example file | `README.md` (Secret handling) | [§8](../architecture/08-crosscutting-concepts.md) | `.env.example`, `.dockerignore`, `.gitignore` | None (no automated test). The Docker ignore file excludes env files, but the git ignore file has no rule for them. | Partial |
| NFR-12 | Interpret the 24 hand-written paraphrased notes correctly with the live model | `README.md` (Testing) | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) | `scripts/eval_paraphrases.py`, `tests/data/paraphrases.json` | None (no automated test). The manual script calls the live model. | Unverified |
| NFR-13 | Fall back to defaults for bad or out-of-range configuration values, so startup never fails | `README.md` (Configuration) | [§8](../architecture/08-crosscutting-concepts.md), [§7](../architecture/07-deployment-view.md) | `app/config.py` | `tests/test_interpreter.py` (test_config_bad_numbers_fall_back, test_config_defaults_with_nothing_configured) | Implemented |

## 4. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 22 |
| Non-functional requirements (NFR) | 13 |
| Total requirements | 35 |
| With an automated pytest test | 29 (22 FR and 7 NFR) |
| Without an automated pytest test | 6 (NFR-06, NFR-07, NFR-08, NFR-09, NFR-11, NFR-12) |
| Status Implemented | 31 |
| Status Partial | 3 (FR-13, FR-22, NFR-11) |
| Status Not implemented | 0 |
| Status Unverified | 1 (NFR-12) |

The test count is per requirement row, not per test function. The pytest suite has
118 functions whose names start with the test prefix, before parametrization.
Parametrized tests run more than once.

## 5. Gaps

### Requirements without automated tests
- NFR-06 and NFR-07: checked only by the CI smoke test in `.github/workflows/image.yml`.
  The image pipeline does not run pytest.
- NFR-08 and NFR-09: no test covers the single-worker setting or startup without a key.
- NFR-11: no test checks ignore rules.
- NFR-12: needs a live model and a manual run.

### Live model behaviour
- FR-03, FR-04 and FR-09 are tested with model output that is stubbed. A real model
  answer is checked only by `scripts/eval_paraphrases.py`, which is manual.

### Partial or missing behaviour
- FR-13: a plan that fails replay in both the LP tier and the fallback tier is still
  returned. The code returns the LP plan in that case (`app/pipeline.py`).
- FR-22: the rule-based reader is implemented and tested, but no runtime path calls it.
  The degraded mode for a model outage therefore uses `no_op` only.
- NFR-11: the README says the local env file is ignored by git. The git ignore file
  has no rule for it, and the example file is negated. Only the Docker ignore file excludes it.

### Documented but missing in code
- `README.md` draws a SQLite or Postgres store in its architecture diagram. The code
  has no database. The only state is the in-memory cache.
- `README.md` describes an external uptime monitor that pings the health endpoint every
  5 minutes. The monitor is not in the repository, so this is not verifiable here.
- `README.md` says no regex classifier decides directive types. The module
  `app/rule_fallback.py` is a regex reader. It is not in the runtime path, but it
  exists in the package.
