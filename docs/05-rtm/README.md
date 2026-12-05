# Requirements traceability matrix

The requirements below come from three sources: the preliminary problem statement in the repository
(`ProblemSet/`), the README (feature lists, API reference, configuration and limits), and behaviour that the
code clearly implements. They were traced against commit `e218254` on 2026-12-06. The first version of this
matrix was written on 2026-12-05 in the older layout, and it was moved to this file on 2026-12-06. The
existing IDs keep their meaning.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

Note on tests: the API and interpreter tests stub the language model. They check how the service handles
the model's output, not the model's answers. This matrix never runs the tests; a verification entry names
the test that exercises the requirement.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Expose a health endpoint at `GET /health` that returns status ok | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06 | [§3](../02-arc42/03-context-and-scope.md#technical-context) | `app/main.py` | `tests/test_api.py` (test_health_and_root) | Implemented |
| FR-02 | Accept a 24-hour scenario on `POST /optimize-energy` and return the interpretation and the hourly plan | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06 | [§6](../02-arc42/06-runtime-view.md#scenario-1-normal-planning-request), [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) | `app/main.py`, `app/pipeline.py`, `app/schemas.py` | `tests/test_api.py` (test_full_response_matches_reference) | Implemented |
| FR-03 | Return exactly one `directive_interpretation` entry per operator note, in `note_index` order | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§5](../02-arc42/05-building-block-view.md#level-2-inside-the-api-service), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_output_is_ordered_by_note_index_regardless_of_input_order, test_missing_note_becomes_safe_no_op) | Implemented |
| FR-04 | Interpret operator notes with a Gemini model, in one call per request | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §02 (LLM requirement) | [§5](../02-arc42/05-building-block-view.md#level-2-inside-the-api-service), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md), [ADR-0007](../04-adr/0007-gemini-model-and-key-cascade.md) | `app/interpreter.py`, `app/llm.py` | `tests/test_interpreter.py` (test_happy_path_normalizes_and_orders, test_llm_request_shape_and_key_stays_out_of_the_url). The model is stubbed. | Implemented |
| FR-05 | Accept only the six directive types, and report anything else as `no_op` | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §04.1 | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/schemas.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_unknown_directive_type) | Implemented |
| FR-06 | Report an irrelevant note with `applies` false, `directive_type` `no_op` and `structured_adjustment` null | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§5](../02-arc42/05-building-block-view.md#level-2-inside-the-api-service), [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/guardrails.py`, `app/interpreter.py` | `tests/test_guardrails.py` (test_applies_is_forced_from_the_type) | Implemented |
| FR-07 | Give each directive a `structured_adjustment` with exactly the key set its type requires | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §04.1 | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/schemas.py`, `app/guardrails.py` | `tests/test_guardrails.py` (test_adjustment_key_set_must_be_exact), `tests/test_normalize.py` (test_exact_key_sets_for_every_type) | Implemented |
| FR-08 | Treat time windows as whole hours, with start included and end excluded, and let them wrap past midnight | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 | [§5](../02-arc42/05-building-block-view.md#note-interpretation), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py` | `tests/test_normalize.py` (test_window_end_is_exclusive, test_window_wraps_past_midnight) | Implemented |
| FR-09 | Apply a solar reduction as a remaining factor, so an 80 percent reduction gives 0.2 | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.1 and §04.2 | [§8](../02-arc42/08-crosscutting-concepts.md#numerical-handling), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/interpreter.py`, `app/directives.py` | `tests/test_normalize.py` (test_eighty_percent_reduction_is_exactly_point_two) | Implemented |
| FR-10 | Convert a percent-of-capacity battery reserve to kWh, using the capacity in the request | `README.md` (Why this split) | [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md), [§5](../02-arc42/05-building-block-view.md#note-interpretation) | `app/interpreter.py` | `tests/test_normalize.py` (test_percent_reserve_uses_this_battery) | Implemented |
| FR-11 | Apply reserve, no-charge, no-discharge and grid-cap directives as hard LP constraints | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.3 | [§5](../02-arc42/05-building-block-view.md#planning), [ADR-0003](../04-adr/0003-linear-programming-optimizer.md) | `app/directives.py`, `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost, test_zero_valued_directives_are_binding). The public samples contain reserve, no-charge, no-discharge and grid-cap directives. | Implemented |
| FR-12 | Minimize total grid cost over 24 hours, subject to all energy and battery rules | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.2 | [§5](../02-arc42/05-building-block-view.md#planning), [ADR-0003](../04-adr/0003-linear-programming-optimizer.md) | `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost) | Implemented |
| FR-13 | Replay each plan with an independent validator before returning it | `README.md` (Architecture, stage 7) | [§5](../02-arc42/05-building-block-view.md#level-1-the-service), [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) | `app/validator.py`, `app/pipeline.py` | `tests/test_optimizer_samples.py` (test_decimal_fuzz_stays_valid_and_beats_fallback), `tests/test_api.py` (test_full_response_matches_reference). The replay runs on each optimal LP plan and on the elastic plan. The fallback plan is replayed only when an optimal LP plan fails replay. A failed replay in both tiers still returns the LP plan (see Gaps). | Partial |
| FR-14 | Recompute `total_grid_kwh`, `total_cost_bdt` and `peak_grid_kwh` from the returned hourly plan | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §05.2 and `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#numerical-handling) | `app/validator.py` (totals), `app/pipeline.py` | `tests/test_api.py` (test_full_response_matches_reference) | Implemented |
| FR-15 | When the strict LP is infeasible, solve an elastic LP that violates the fewest kWh, and never drop a directive | `README.md` (Optimization method) | [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md), [§6](../02-arc42/06-runtime-view.md#scenario-3-strict-model-infeasible) | `app/optimizer.py`, `app/pipeline.py` | `tests/test_optimizer_samples.py` (test_infeasible_strict_model_gets_minimal_violation_plan), `tests/test_api.py` (test_over_strict_interpretation_never_ignores_the_directive_entirely) | Implemented |
| FR-16 | Return HTTP 400 for malformed or structurally invalid requests, and HTTP 422 for an impossible battery state | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06.1 | [§6](../02-arc42/06-runtime-view.md#error-responses), [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/main.py`, `app/schemas.py` | `tests/test_api.py` (test_structurally_invalid_requests_get_400, test_impossible_battery_state_gets_422) | Implemented |
| FR-17 | Return a controlled HTTP 500 with no stack trace on an unexpected error | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` §06.1 | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `app/main.py` | `tests/test_api.py` (test_unhandled_error_is_a_controlled_500) | Implemented |
| FR-18 | Parse the body as JSON whatever the `Content-Type` header says, and accept unordered hours and extra fields | `README.md` (API reference) | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/main.py`, `app/schemas.py` | `tests/test_api.py` (test_valid_json_is_accepted_whatever_the_content_type, test_extra_fields_and_unordered_hours_are_tolerated) | Implemented |
| FR-19 | Re-ask the model once when its output fails the guardrails, and keep the better answer for each note | `README.md` (Guardrails) | [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md), [§6](../02-arc42/06-runtime-view.md#scenario-1-normal-planning-request) | `app/interpreter.py` | `tests/test_interpreter.py` (test_reask_repairs_a_bad_first_answer, test_reask_merges_per_note_when_both_answers_are_flawed) | Implemented |
| FR-20 | Return HTTP 200 with a valid plan when the model is unavailable, with every note reported as `no_op` | `README.md` (Reliability) | [§6](../02-arc42/06-runtime-view.md#scenario-2-model-unavailable), [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) | `app/interpreter.py`, `app/pipeline.py`, `app/fallback.py` | `tests/test_interpreter.py` (test_llm_error_gives_all_no_op_and_is_not_cached), `tests/test_api.py` (test_interpreter_crash_still_returns_a_valid_plan) | Implemented |
| FR-21 | Cache validated interpretations in memory, keyed by the notes and the battery capacity | `README.md` (Reliability) | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0006](../04-adr/0006-docker-render-single-worker.md) | `app/interpreter.py` | `tests/test_interpreter.py` (test_cache_hit_does_not_call_the_model_again, test_cache_key_includes_notes_and_capacity) | Implemented |
| FR-22 | Read notes with a rule-based reader when every model call has failed | Inferred from code (module docstring of `app/rule_fallback.py`) | [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md), [§5](../02-arc42/05-building-block-view.md#level-1-the-service) | `app/rule_fallback.py`. The module is not called by `app/interpreter.py` or `app/pipeline.py`. | `tests/test_rule_fallback.py` (test_paraphrase, test_public_case). These tests call the module directly. | Partial |
| FR-23 | Answer `GET /` with a short service summary that names the two endpoints | Inferred from code (`app/main.py`, root route) | [§3](../02-arc42/03-context-and-scope.md#technical-context) | `app/main.py` | `tests/test_api.py` (test_health_and_root) | Implemented |
| FR-24 | Accept one to three operator notes per request, each non-blank, and reject any other count with HTTP 400 | `README.md` (API reference, request body) | [§6](../02-arc42/06-runtime-view.md#error-responses), [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/schemas.py`, `app/main.py` | `tests/test_api.py` (test_structurally_invalid_requests_get_400: "four notes", "no notes", "blank note") | Implemented |
| FR-25 | Cap each explanation at 300 characters, on a single line | `README.md` (Guardrails) | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/guardrails.py` | `tests/test_guardrails.py` (test_explanation_is_capped_and_whitespace_collapsed) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Answer each request within the 25 second deadline, with model work capped at the total budget (18 seconds by default) and each call at 7 seconds | `README.md` (Reliability) | [§10](../02-arc42/10-quality-requirements.md#quality-scenarios), [§6](../02-arc42/06-runtime-view.md#scenario-4-request-deadline), [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) | `app/main.py`, `app/config.py`, `app/llm.py` | `tests/test_interpreter.py` (test_llm_never_starts_a_call_past_the_deadline, test_llm_hung_upstream_is_cut_off_at_the_deadline). No end-to-end timing test exists. | Implemented |
| NFR-02 | Keep the Gemini key out of URLs, logs and error responses | `README.md` (Secret handling) | [§8](../02-arc42/08-crosscutting-concepts.md#secrets) | `app/llm.py`, `app/config.py` | `tests/test_interpreter.py` (test_llm_logs_never_contain_a_key_or_url) | Implemented |
| NFR-03 | Solve each LP with a 5 second time limit, and fall back from CBC to HiGHS | `README.md` (Optimization method) | [ADR-0003](../04-adr/0003-linear-programming-optimizer.md), [§8](../02-arc42/08-crosscutting-concepts.md#concurrency) | `app/optimizer.py` | `tests/test_optimizer_samples.py` (test_warm_up_picks_a_solver) | Implemented |
| NFR-04 | Compare kWh and BDT values within a tolerance of 0.01 | `README.md` (File map) and `app/schemas.py` | [§2](../02-arc42/02-architecture-constraints.md#technical-constraints), [§10](../02-arc42/10-quality-requirements.md#quality-scenarios) | `app/schemas.py`, `app/validator.py` | `tests/test_optimizer_samples.py` (test_matches_reference_cost) | Implemented |
| NFR-05 | Ask the model for deterministic output: temperature 0 and a JSON response schema | `README.md` (Architecture) | [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `app/llm.py`, `app/interpreter.py` | `tests/test_interpreter.py` (test_llm_request_shape_and_key_stays_out_of_the_url, test_schema_uses_the_gemini_dialect) | Implemented |
| NFR-06 | Build a Debian slim linux amd64 image that runs as a non-root user and smoke-tests the solver at build time | `README.md` (Run with Docker) | [§7](../02-arc42/07-deployment-view.md#build), [ADR-0006](../04-adr/0006-docker-render-single-worker.md) | `Dockerfile` | `.github/workflows/image.yml` (CI smoke test only; no unit test) | Implemented |
| NFR-07 | Publish the container image only after a smoke test passes | `README.md` (Deployment notes) | [§7](../02-arc42/07-deployment-view.md#continuous-integration) | `.github/workflows/image.yml` | `.github/workflows/image.yml` (CI smoke test step; no unit test, and the pipeline does not run pytest) | Implemented |
| NFR-08 | Run one uvicorn worker, because the cache and the warm solver live in process memory | `README.md` (Deployment notes) | [§8](../02-arc42/08-crosscutting-concepts.md#concurrency), [ADR-0006](../04-adr/0006-docker-render-single-worker.md) | `Dockerfile` | None (no automated test) | Implemented |
| NFR-09 | Start and answer `GET /health` without an API key, network access or a working solver | `README.md` (Reliability, Startup) | [§10](../02-arc42/10-quality-requirements.md#quality-scenarios) (QS-10), [§7](../02-arc42/07-deployment-view.md#hosting-on-render) | `app/main.py`, `app/llm.py`, `app/optimizer.py` | None (no automated test) | Implemented |
| NFR-10 | Never raise from the guardrails on hostile model output | Inferred from code (module docstring of `app/guardrails.py`) | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation) | `app/guardrails.py` | `tests/test_guardrails.py` (test_never_raises_on_hostile_input) | Implemented |
| NFR-11 | Keep secrets out of the repository: ignore the local env file, and list only variable names in the example file | `README.md` (Secret handling) | [§8](../02-arc42/08-crosscutting-concepts.md#secrets) | `.env.example`, `.dockerignore`, `.gitignore` | None (no automated test). The Docker ignore file excludes env files, but the git ignore file has no rule for them. | Partial |
| NFR-12 | Interpret the 24 hand-written paraphrased notes correctly with the live model | `README.md` (Testing) | [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) | `scripts/eval_paraphrases.py`, `tests/data/paraphrases.json` | None (no automated test). The manual script calls the live model. | Unverified |
| NFR-13 | Fall back to defaults for bad or out-of-range configuration values, so startup never fails | `README.md` (Configuration) | [§8](../02-arc42/08-crosscutting-concepts.md#configuration), [§7](../02-arc42/07-deployment-view.md#environment-variables) | `app/config.py` | `tests/test_interpreter.py` (test_config_bad_numbers_fall_back, test_config_defaults_with_nothing_configured) | Implemented |
| NFR-14 | Allow at most `LLM_MAX_CONCURRENCY` model calls in flight across all requests | `README.md` (Configuration) | [§8](../02-arc42/08-crosscutting-concepts.md#concurrency), [ADR-0007](../04-adr/0007-gemini-model-and-key-cascade.md) | `app/llm.py`, `app/config.py` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 39 (25 FR, 14 NFR) |
| With an automated pytest test | 32 (25 FR and 7 NFR) |
| Implemented / Partial / Not implemented / Unverified / Removed | 35 / 3 / 0 / 1 / 0 |

The test count is per requirement row, not per test function. The pytest suite has 118 test functions whose
names start with the test prefix, before parametrization. Parametrized tests run more than once.

Requirements added on 2026-12-06: FR-23, FR-24, FR-25 and NFR-14. No existing ID was changed or reused.

## Gaps

### Requirements without automated tests

- NFR-06 and NFR-07: checked only by the CI smoke test in `.github/workflows/image.yml`. The image pipeline
  does not run pytest.
- NFR-08 and NFR-09: no test covers the single-worker setting or startup without a key.
- NFR-11: no test checks the ignore rules.
- NFR-12: needs a live model and a manual run.
- NFR-14: no test covers the concurrency limit.

### Live model behaviour

- FR-03, FR-04 and FR-09 are tested with model output that is stubbed. A real model answer is checked only by
  `scripts/eval_paraphrases.py`, which is manual.

### Partial or missing behaviour

- FR-13: a plan that fails replay in both the LP tier and the fallback tier is still returned. The code returns
  the LP plan in that case (`app/pipeline.py`).
- FR-22: the rule-based reader is implemented and tested, but no runtime path calls it. The degraded mode for a
  model outage therefore uses `no_op` only.
- NFR-11: the README says the local env file is ignored by git. The git ignore file has no rule for it. The
  example file is allowed, and only the Docker ignore file excludes the env file.

### Documented but missing in code

- `README.md` draws a SQLite or Postgres store in its architecture diagram. The code has no database. The only
  state is the in-memory cache.
- `README.md` describes an external uptime monitor that pings the health endpoint every 5 minutes. The monitor
  is not in the repository, so this cannot be verified here.
- `README.md` says no regex classifier decides directive types. The module `app/rule_fallback.py` is a regex
  reader. It is not in the runtime path, but it exists in the package.

**Evidence:** `README.md`, `app/`, `tests/`, `scripts/`, `.github/workflows/image.yml`, `Dockerfile`, `.gitignore`, `.dockerignore`, `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf`
