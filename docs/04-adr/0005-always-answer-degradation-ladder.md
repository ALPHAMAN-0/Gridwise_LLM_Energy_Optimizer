---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Always answer through a degradation ladder

## Context and Problem Statement

The judge scores valid, well-formed plans. A request that returns an error, or that takes 30 seconds or more, scores nothing for that scenario. Three things can fail during a request: the model (rate limits, outages, timeouts), the LP (infeasible directives, solver failures) and the request itself (a hang anywhere). Operator notes can also describe constraints that cannot all hold at once. How should the service respond when a stage fails?

## Decision Drivers

* A scored request needs a valid, well-formed answer
* The answer must arrive before the judge's 30 second limit
* A plan must never break the physical battery and energy rules

## Considered Options

* Return a degradation ladder that always ends in a plan
* Return an error status when the model or the solver fails
* Drop an infeasible directive and re-solve
* Retry the model until it answers

## Decision Outcome

Chosen option: "Degradation ladder that always ends in a plan", because the judge scores plans, and the README states that the service always answers.

Each request goes through a fixed ladder that always ends in a plan:

1. Interpret the notes. If the model is unavailable, every note becomes `no_op`.
2. Solve the strict LP with every accepted directive as a hard constraint.
3. Replay every optimal plan with the independent validator.
4. If the strict LP is infeasible, solve an elastic LP. Grid caps and reserves get penalized slack, and physical rules stay hard. Replay the result against the physical rules.
5. If no LP tier produces a valid plan, return the fallback plan: solar first, grid for the rest, battery idle.
6. An outer 25 second deadline returns the emergency plan with HTTP 200.

Directives are relaxed by the smallest amount and never dropped silently.

### Consequences

* Good, because every well-formed request gets HTTP 200 with a plan that obeys the physical rules.
* Good, because model outages degrade to "no interpreted directives", which is still a valid plan.
* Bad, because the fallback plan is not optimal and ignores grid caps and reserves above the starting level.
* Bad, because a model outage is silent to the client. Only the logs show it.

### Confirmation

`app/pipeline.py` (`_plan`, `run`, `emergency`) implements the ladder. `tests/test_optimizer_samples.py` checks the elastic tier (`test_infeasible_strict_model_gets_minimal_violation_plan`). `tests/test_api.py` checks that an interpreter crash still returns a valid plan (`test_interpreter_crash_still_returns_a_valid_plan`).

## Pros and Cons of the Options

### Return an error status when the model or the solver fails

* Good, because the failure is clearly signalled.
* Bad, because a scored request then gets nothing.

### Drop an infeasible directive and re-solve

* Good, because it is simple, and the remaining plan always satisfies the remaining rules.
* Bad, because the schedule ignores a rule the operators asked for. The README says under-constraining is what fails the ground-truth replay, while over-constraining only costs money.

### Retry the model until it answers

* Good, because a second or third answer may read the notes better.
* Bad, because it can exceed the time limit. The README sets the total model budget at 18 seconds by default.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app/pipeline.py`, `app/main.py`, `app/fallback.py`, `README.md` (Reliability). The date is the first commit that added `app/pipeline.py` (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known gaps of this decision are listed in the [risks section](../02-arc42/11-risks-and-technical-debt.md) (R-03 and R-04).
