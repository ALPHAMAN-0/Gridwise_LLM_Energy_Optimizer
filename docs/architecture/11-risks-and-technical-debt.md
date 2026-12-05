# 11. Risks and technical debt

Each item is seen in the code, the configuration or the documentation. Items are
ordered by how much they matter for the repository's safety and correctness.

## Risks

| ID | Risk | Evidence | Impact | Suggested mitigation |
|----|------|----------|--------|----------------------|
| R-01 | A local env file holding the Gemini key could be committed to git | `.gitignore` has the negation for the example file but no rule that ignores the env file. The README says the env file is ignored. | Credential leak to a public repository | Add an ignore rule for the env file and for env files with other suffixes, keep the example negation, and scan staged changes before each commit |
| R-02 | The public planning endpoint has no authentication and no rate limit | `app/main.py` has no auth or limit. Each call can spend model quota and time. | Quota exhaustion, degraded answers for judges | Put a gateway or proxy with rate limits in front of the service, or add a shared token check. Not in scope of the current code. |
| R-03 | An LP plan that fails replay can still be returned | In `app/pipeline.py`, when the LP plan fails replay and the fallback also fails replay, the LP plan is returned | An invalid plan reaches the judge | Return the plan with the fewest violations and log an error, and add a test for the double failure |
| R-04 | The rule-based reader is not used at runtime, although the README says there is no regex classifier | `app/rule_fallback.py` is imported only by `tests/test_rule_fallback.py`. `app/interpreter.py` never calls it. | Degraded mode silently gives no directives when the model fails | Wire it into the unavailable path with a test, or remove it and update the README |
| R-05 | Documentation shows a database that the code does not have | The README architecture diagram shows a SQLite or Postgres store. No database code exists. | Misleading design picture for reviewers | Correct the README diagram to show the in-memory cache |
| R-06 | Two different budgets for the LLM total time | `render.yaml` sets 14 seconds. The README, `.env.example` and the code default are 18 seconds. | Production behaviour differs from the documented default | Document the production value next to the default, or align the two |
| R-07 | The CI workflow does not run the test suite | `.github/workflows/image.yml` builds and smoke-tests the image only | Regressions can reach the published image | Add a job that installs the dev requirements and runs pytest before the image is pushed |
| R-08 | Preview model identifiers are in the default cascade | `app/config.py` default list includes preview model ids | Model may be changed or retired by the provider | Keep the cascade ordered, watch model errors in logs, and re-run the paraphrase eval when models change |
| R-09 | Cold starts on the free hosting plan | `README.md` says free instances sleep, and a cold start can exceed the judge limit. The keep-alive monitor is outside the repository. | Slow first answer, judge timeout | Keep the external monitor running, or move to a plan that does not sleep |
| R-10 | Prompt injection through operator notes | Notes are sent to the model inside the prompt. The prompt says notes are data. Guardrails limit types and ranges, but a note can still steer an allowed directive. No test covers injected instructions. | Plan follows an injected instruction within the allowed types | Keep guardrails and the replay check. Keep the prompt rule. Add injected-instruction notes to the paraphrase eval set. |
| R-11 | Solver thread outlives the request deadline | `app/main.py` times out the request, but the solver runs in a worker thread that cannot be cancelled | Extra CPU use after a timeout, bounded by the 5 second solver limit | Accept for now. Monitor if load grows. |
| R-12 | Dockerfile base image is pinned by tag and dependencies have no hashes | `Dockerfile` uses a tag, and `requirements.txt` pins versions without hashes | A rebuilt image may differ | Pin the base image by digest and use hash-checked installs |

## Technical debt

| ID | Debt | Where | Note |
|----|------|-------|------|
| TD-01 | Unused module kept in the package | `app/rule_fallback.py` | Same as R-04. Decide to wire or remove. |
| TD-02 | Documentation drift on budgets and storage | `README.md`, `render.yaml` | Same as R-05 and R-06 |
| TD-03 | Live model path has no automated test | `scripts/eval_paraphrases.py`, `scripts/run_samples.py` | Manual scripts need a key and network |
| TD-04 | Image pipeline does not gate on unit tests | `.github/workflows/image.yml` | Same as R-07 |

## Accepted trade-offs

| Trade-off | Why it is accepted | Record |
|-----------|--------------------|--------|
| One worker, in-memory cache, no shared state | Simple to run on a free instance with 512 MB | [ADR-0006](../adr/0006-docker-render-single-worker.md) |
| Fallback plan ignores grid caps and reserves | It is the last resort and must always be valid | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) |
| Whole-hour windows only | The judge contract cannot express part of an hour | [§12](12-glossary.md) |
