---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Solve the schedule as a linear program with PuLP and CBC

## Context and Problem Statement

The judge scores total cost against a reference optimum within 0.01 BDT. The problem has 24 hours and five continuous variables per hour (grid, solar used, charge, discharge and battery energy), with linear costs and constraints. The battery model has no efficiency losses (README). The solver must run inside the container, and each request has a latency budget of a few seconds. How should the 24-hour schedule be computed?

## Decision Drivers

* The total cost must match the reference optimum within the 0.01 tolerance
* The solver must run inside the Debian container without network access
* Each solve must have a bounded run time

## Considered Options

* Linear program with PuLP 3.3.2, the bundled CBC solver, and HiGHS as an in-process fallback
* Greedy rule that ranks hours by tariff
* The language model writes the schedule
* Mixed integer program
* CBC only, with no fallback

## Decision Outcome

Chosen option: "Linear program with PuLP and CBC, with HiGHS as the fallback", because the model is small and linear, so an LP is exact and fast, and it reproduces the reference cost on the public samples.

### Consequences

* Good, because the LP reproduces the reference cost on all 10 public sample cases under both solvers (README).
* Good, because the post-solve step derives grid and solar amounts in closed form, so the balance and battery equations hold exactly in the emitted numbers.
* Bad, because two solver backends must be kept working, and every test runs under each available solver.
* Bad, because the model cannot express part-hour actions or efficiency losses.

### Confirmation

`requirements.txt` pins `PuLP==3.3.2` and `highspy==1.15.1`. `app/optimizer.py` holds the solver order (`_CANDIDATES`), the warm-up probe (`warm_up`) and the closed-form post-solve (`_build_plan`). `tests/test_optimizer_samples.py` checks the reference cost (`test_matches_reference_cost`) and the warm-up choice (`test_warm_up_picks_a_solver`).

## Pros and Cons of the Options

### Greedy rule that ranks hours by tariff

* Good, because it is very fast and has no solver dependency.
* Bad, because it cannot guarantee the optimum (inferred).
* Bad, because it is harder to honour every directive together (inferred).

### The language model writes the schedule

* Good, because no solver code is needed.
* Bad, because the README states that models are unreliable at exact arithmetic.
* Bad, because the judge checks every energy balance to a 0.01 tolerance.

### Mixed integer program

* Good, because it could model one action per hour directly.
* Bad, because it is slower and harder to bound in time (inferred).
* Neutral, because the LP already gives one net action per hour after netting, so integer variables are not needed (inferred).

### CBC only, with no fallback

* Good, because there is one solver to test.
* Bad, because the CBC subprocess needs a writable temporary directory and can fail in a locked-down container. The code comments name this failure mode.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `app/optimizer.py`, `requirements.txt`, `README.md` (Optimization method), `tests/test_optimizer_samples.py`. The date is the first commit that added `app/optimizer.py` (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.
