# ADR-0004: Use the LLM to produce an intermediate form and let code do the arithmetic

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is "unknown" because the repository does not show it.

## Context

The competition requires an LLM in the note interpretation path. Notes are free
text, often paraphrased, and they mix real constraints with distractors. The judge
checks hour windows exactly and numbers to a 0.01 tolerance. The README names two
classic failures of language-model-only reading: an end hour that is included when
it should not be, and a percentage that is inverted or scaled wrongly. Model output
is also untrusted and may be malformed. The whole interpretation must fit a time
budget of about 18 seconds in one request.

## Decision

The model returns an intermediate form that stays close to the note's wording. It
gives clock times as written, a percentage with a direction (remaining or
reduction), and a reserve value with a unit. Deterministic code expands hours,
applies the arithmetic and enforces the schema through guardrails. All notes go in
one call, with temperature 0 and a JSON response schema. If the output fails the
guardrails, the model gets one re-ask that lists the problems.

## Alternatives Considered

### Alternative 1: The model returns hour lists and final factors
- **Pros**: Less code. The model does everything in one step.
- **Cons**: The README names off-by-one windows and mis-scaled numbers as the main
  failure modes of this design.
- **Why not**: The judge scores these errors directly. The README records the choice
  to keep arithmetic in code.

### Alternative 2: A keyword or regex classifier as the main interpreter
- **Pros**: Deterministic. No network.
- **Cons**: Brittle against paraphrase. The README says no keyword matcher decides the
  directive type.
- **Why not**: The problem statement expects an LLM to read the notes (inferred from
  the README and the problem statement).

### Alternative 3: One model call per note
- **Pros**: Each note is read on its own.
- **Cons**: More round trips inside the time budget. The model cannot see distractor
  notes next to real ones.
- **Why not**: The README says one call keeps the latency within the limit and makes
  no-op decisions more stable.

### Alternative 4: The vendor SDK instead of a REST client
- **Pros**: Less code for retries and request shapes.
- **Cons**: Less control over timeouts, key rotation and the total time budget.
- **Why not**: (inferred) The client module docstring says the REST client was chosen
  to enforce a hard wall-clock budget and graceful degradation across models and keys.

## Consequences

### Positive
- Arithmetic is exact and tested in plain code.
- Each model answer is checked before it can change the schedule.
- Repeated scenarios are served from the cache with no model call.

### Negative
- Two layers must agree: the prompt's intermediate form and the normalization code.
- Every new directive wording needs prompt and test changes.

### Risks
- The model may return a plausible but wrong reading that passes the guardrails.
  Guardrails check shape and range, not meaning. The paraphrase eval is the check for meaning.
- Preview model identifiers in the default cascade may change or be withdrawn.
