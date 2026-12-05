---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Use the LLM to produce an intermediate form and let code do the arithmetic

## Context and Problem Statement

The competition requires a language model in the note interpretation path. Notes are free text, often paraphrased, and they mix real constraints with distractors. The judge checks hour windows exactly and numbers to a 0.01 tolerance. The README names two classic failures of language-model-only reading: an end hour that is included when it should not be, and a percentage that is inverted or scaled wrongly. Model output is also untrusted and may be malformed, and the whole interpretation must fit a time budget of about 18 seconds per request. How should the model and the code divide the work?

## Decision Drivers

* Hour windows must be exact, including the exclusive end hour
* Percentages and kWh values must be exact to the 0.01 tolerance
* Model output must be checked before it can change the schedule

## Considered Options

* The model returns an intermediate form, and code expands hours and applies the arithmetic
* The model returns hour lists and final factors
* A keyword or regex classifier as the main interpreter
* One model call per note
* The vendor SDK instead of a REST client

## Decision Outcome

Chosen option: "The model returns an intermediate form, and code expands hours and applies the arithmetic", because models are good at reading text and poor at exact arithmetic, and the judge scores the arithmetic directly.

The model returns clock times as written, a percentage with a direction (remaining or reduction), and a reserve value with a unit. Deterministic code expands hours, applies the arithmetic and enforces the schema through guardrails. All notes go in one call, with temperature 0 and a JSON response schema. The model does not receive the battery capacity, so it cannot pre-multiply a share of capacity. If the output fails the guardrails, the model gets one re-ask that lists the problems.

### Consequences

* Good, because the arithmetic is exact and tested in plain code (`tests/test_normalize.py`).
* Good, because each model answer is checked before it can change the schedule.
* Good, because repeated scenarios are served from the in-memory cache with no model call.
* Bad, because two layers must agree: the prompt's intermediate form and the normalization code.
* Bad, because every new directive wording needs prompt and test changes.

### Confirmation

`app/interpreter.py` holds the response schema (`RESPONSE_SCHEMA`), the normalization (`normalize_item`) and the prompt examples (`FEW_SHOT_EXAMPLES`). `tests/test_normalize.py` checks the arithmetic, for example `test_eighty_percent_reduction_is_exactly_point_two`. `scripts/eval_paraphrases.py` checks meaning with the live model. It is manual and is not part of the automated suite.

## Pros and Cons of the Options

### The model returns hour lists and final factors

* Good, because there is less code and the model does everything in one step.
* Bad, because the README names off-by-one windows and mis-scaled numbers as the main failure modes of this design.
* Neutral, because the judge scores these errors directly, so the design was not kept.

### A keyword or regex classifier as the main interpreter

* Good, because it is deterministic and needs no network.
* Bad, because it is brittle against paraphrase. The README says no keyword matcher decides the directive type.

### One model call per note

* Good, because each note is read on its own.
* Bad, because it needs more round trips inside the time budget.
* Bad, because the model cannot see distractor notes next to real ones. The README says one call makes no-op decisions more stable.

### The vendor SDK instead of a REST client

* Good, because it needs less code for retries and request shapes.
* Bad, because it gives less control over timeouts, key rotation and the total time budget. The module docstring of `app/llm.py` says the REST client was chosen for a hard wall-clock budget and graceful degradation across models and keys.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app/interpreter.py`, `app/guardrails.py`, `app/llm.py`, `README.md` (Why this split). The date is the first commit that added `app/interpreter.py` (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed. Model cascade and key handling are in [ADR-0007](0007-gemini-model-and-key-cascade.md).
