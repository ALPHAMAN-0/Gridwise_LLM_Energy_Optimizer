# 1. Introduction and goals

This section says what the system is for, what it must do, which qualities matter most and who cares about them.

## Purpose

GridWise is an HTTP service built for the BUP CSE Fest 2026 preliminary round, an LLM-assisted energy
scheduling challenge. A campus has grid supply, rooftop solar and a battery. For the next 24 hours the
service receives:

- the forecast for each hour: demand, solar output and grid tariff;
- the battery description: capacity, starting level, minimum level and rate limits;
- one to three free-text operator notes that may change the day's operating rules.

The service returns two things. The first is a machine-checkable reading of each note. The second is a
low-cost hourly plan for grid, solar and battery that obeys every energy rule and every directive it
accepted.

## Requirements overview

The key features below are the main functional requirements. The full list, with IDs, sources and
status, is in the [requirements traceability matrix](../05-rtm/README.md).

- **Note interpretation with a language model.** One Gemini call reads all notes and returns an
  intermediate form. Code turns that form into the six allowed directive types (FR-04, FR-05).
- **Deterministic guardrails.** Every interpreted entry is checked. Invalid entries get one re-ask, and
  then are demoted to `no_op` (FR-03, FR-19).
- **Cost-optimal schedule.** A 24-hour linear program minimizes grid cost under the energy, battery,
  solar, rate, window and grid-cap rules (FR-11, FR-12).
- **Independent replay.** A second implementation of the rules checks each plan before it is returned
  (FR-13).
- **Always a valid answer.** If the model is down, every note is reported as `no_op` and the solver still
  plans the day. If no solver works, a fallback plan is returned (FR-20, FR-15).
- **Strict request validation.** Malformed input gets HTTP 400, and a battery state that can never be
  valid gets HTTP 422 (FR-16, FR-24).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Functional suitability: correct and cost-optimal plans | The judge scores interpretation and cost against a reference optimum (problem statement, README) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 2 | Reliability: always a valid, well-formed answer | A request that fails or times out scores nothing for that scenario ([ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md)) | NFR-09 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-20 |
| 3 | Performance efficiency: answer before the time limit | The judge fails any request that takes 30 seconds or more (README) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Security: model output is untrusted, and secrets stay out of code, logs and responses | The Gemini key is a credential, and model output must not reach the solver unchecked ([ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md)) | NFR-02, NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| API Client (judge harness in the competition) | Exact field names, status codes and value types. Valid plans for hidden scenarios. |
| Maintainer | Builds, runs, changes and documents the service. |
| Campus operator (as described in the problem statement) | Writes the operator notes. The notes are synthetic in this round. |
| Reader of the repository | An accurate picture of the design and its limits. |

**Evidence:** `README.md`, `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` (sections 01 and 02), `app/main.py`, `app/pipeline.py`
