# ADR-0003: Solve the schedule as a linear program with PuLP and CBC

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is "unknown" because the repository does not show it.

## Context

The judge scores cost against a reference optimum within 0.01 BDT. The problem has
24 hours, five continuous variables per hour, and linear costs and constraints. The
battery model has no efficiency losses (README). The solver must run inside the
container, and each request has a latency budget of a few seconds.

## Decision

We model the schedule as a linear program with PuLP 3.3.2. The bundled CBC binary
solves it. When CBC cannot run, the same model is solved in-process by HiGHS through
highspy. A warm-up solve at startup picks the first solver that works. Each solve
has a 5 second time limit. Only the net battery flow is taken from the solver, and
grid and solar amounts are then derived in closed form.

## Alternatives Considered

### Alternative 1: Greedy rule by tariff rank
- **Pros**: Very fast, no solver dependency.
- **Cons**: Cannot guarantee the optimum. Harder to honour every directive together.
- **Why not**: (inferred) The judge requires the reference cost, and the README reports
  an exact match on all ten public samples with the LP.

### Alternative 2: Let the language model write the schedule
- **Pros**: No solver code.
- **Cons**: The README states that models are unreliable at exact arithmetic.
- **Why not**: The judge checks every energy balance to a 0.01 tolerance.

### Alternative 3: Mixed integer program
- **Pros**: Could model one action per hour directly.
- **Cons**: Slower and harder to bound in time.
- **Why not**: (inferred) The LP already gives one net action per hour after netting,
  so integer variables are not needed.

### Alternative 4: CBC only, with no fallback
- **Pros**: One solver to test.
- **Cons**: The CBC subprocess needs a writable temporary directory and can fail in a
  locked-down container. The code comments name this failure mode.
- **Why not**: The fallback to HiGHS keeps the optimal path alive when CBC fails.

## Consequences

### Positive
- The LP reproduces the reference cost on every public sample under each solver.
- The closed-form post-solve keeps balance and battery equations exact in the output.

### Negative
- Two solver backends must be kept working. Each test runs under each available solver.
- The model cannot express part-hour actions or efficiency losses.

### Risks
- A solver upgrade could change the result on degenerate cases. The public-sample
  tests and the fuzz tests guard against this.
- If every solver fails, the service returns the fallback plan, which is not optimal.
