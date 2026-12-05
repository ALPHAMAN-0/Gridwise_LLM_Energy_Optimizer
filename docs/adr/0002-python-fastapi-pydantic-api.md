# ADR-0002: Use Python with FastAPI and Pydantic v2 for the API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is "unknown" because the repository does not show it.

## Context

The competition requires a deployed HTTP API with two endpoints and an exact JSON
contract. The judge sends scenarios and checks field names, status codes and value
types. The planner needs an LP solver, and the model client needs an HTTP library.
The Python ecosystem offers all three. The container image must stay Debian-based
because the solver binary needs glibc.

## Decision

We use Python 3.13 with FastAPI for the routes and Pydantic v2 models for the request
and response shapes. Pydantic runs in strict mode for numbers, so a string is not
accepted where a number is required. Non-finite numbers are rejected.

## Alternatives Considered

### Alternative 1: Flask with hand-written validation
- **Pros**: Smaller framework surface. Familiar to many developers.
- **Cons**: Validation and response shaping must be written by hand. Strict typing
  and the generated interactive docs would need extra work.
- **Why not**: (inferred) The repository relies on typed models for the contract and
  on the interactive docs page that FastAPI generates.

### Alternative 2: A JavaScript or TypeScript web framework
- **Pros**: Single language if the team works in TypeScript.
- **Cons**: The LP stack (PuLP and highspy) and the test tooling are Python packages.
- **Why not**: (inferred) The solver libraries are the deciding factor.

## Consequences

### Positive
- Request validation, error mapping and response models share one definition.
- Exact pins in `requirements.txt` make the image reproducible.
- The interactive API docs page is available at the docs path when the service runs.

### Negative
- Python has a larger memory footprint than a compiled runtime. This matters on a
  512 MB free instance.
- Pydantic v2 behaviour must be checked on every upgrade.

### Risks
- Framework version changes can alter validation error shapes. The tests in
  `tests/test_api.py` cover the error contract to catch this.
