# ADR-0005: Always answer through a degradation ladder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is "unknown" because the repository does not show it.

## Context

The judge scores valid, well-formed plans. A request that returns an error, or that
takes 30 seconds or more, scores nothing for that scenario. Three things can fail
during a request: the model (rate limits, outages, timeouts), the LP (infeasible
directives, solver failures), and the request itself (a hang anywhere). Operator
notes can also describe constraints that cannot all hold at once.

## Decision

Each request goes through a fixed ladder that always ends in a plan:

1. Interpret the notes. If the model is unavailable, every note becomes `no_op`.
2. Solve the strict LP with every accepted directive as a hard constraint.
3. Replay every optimal plan with the independent validator.
4. If the strict LP is infeasible, solve an elastic LP. Grid caps and reserves get
   penalized slack, and physical rules stay hard. Replay it against the physical rules.
5. If no LP tier produces a valid plan, return the fallback plan: solar first, grid
   for the rest, battery idle.
6. An outer 25 second deadline returns the emergency plan with HTTP 200.

Directives are relaxed by the smallest amount and never dropped silently.

## Alternatives Considered

### Alternative 1: Return an error status when the model or solver fails
- **Pros**: Clear signal that something failed.
- **Cons**: A scored request then gets nothing.
- **Why not**: The judge scores plans, and the README states the service always answers.

### Alternative 2: Drop an infeasible directive and re-solve
- **Pros**: Simple. The plan always satisfies the remaining rules.
- **Cons**: The schedule ignores a rule the operators asked for.
- **Why not**: The README says under-constraining is what fails the ground-truth replay,
  and over-constraining only costs money.

### Alternative 3: Retry the model until it answers
- **Pros**: Better interpretation when the first answer fails.
- **Cons**: Can exceed the time limit.
- **Why not**: The model budget is capped in total, and the README sets the cap at 18 seconds by default.

## Consequences

### Positive
- Every well-formed request gets HTTP 200 with a plan that obeys physical rules.
- Model outages degrade to "no interpreted directives", which is still a valid plan.

### Negative
- The fallback plan is not optimal and ignores grid caps and reserves above the start level.
- A model outage is silent to the client. Only logs show it.

### Risks
- A plan that fails replay in both the LP tier and the fallback tier is still returned.
  The code returns the LP plan in that case (known gap, see
  [section 11](../architecture/11-risks-and-technical-debt.md)).
- The rule-based reader that the docstrings describe as the degraded-mode interpreter is not
  wired in, so degraded mode gives no directives (known gap).
