---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Use Python with FastAPI and Pydantic v2 for the API

## Context and Problem Statement

The competition requires a deployed HTTP API with two endpoints and an exact JSON contract. The judge sends scenarios and checks field names, status codes and value types. The planner needs an LP solver, and the model client needs an HTTP library. The container image must stay Debian-based because the solver binary needs glibc. Which language and web framework should the service use?

## Decision Drivers

* Exact request and response shapes, with strict number types
* An LP solver that runs inside the container
* An image that rebuilds identically from pinned versions

## Considered Options

* Python 3.13 with FastAPI and Pydantic v2
* Flask with hand-written validation
* A JavaScript or TypeScript web framework

## Decision Outcome

Chosen option: "Python 3.13 with FastAPI and Pydantic v2", because request validation, error mapping and response models share one definition, and the solver libraries (PuLP and highspy) are Python packages.

### Consequences

* Good, because request validation and response models share one definition in `app/schemas.py`.
* Good, because exact pins in `requirements.txt` make the image reproducible.
* Good, because FastAPI serves interactive API docs at `/docs` while the service runs.
* Bad, because Python uses more memory than a compiled runtime, which matters on a 512 MB free instance.
* Bad, because Pydantic v2 behaviour must be checked again on every upgrade.

### Confirmation

`requirements.txt` pins `fastapi==0.141.1` and `pydantic==2.13.5`. `app/schemas.py` declares the number fields with `strict=True` and rejects NaN and infinity (`allow_inf_nan=False`). `tests/test_api.py` checks the error contract, including the 400 and 422 cases.

## Pros and Cons of the Options

### Flask with hand-written validation

* Good, because it is a smaller framework surface that many developers know.
* Bad, because validation and response shaping would have to be written by hand (inferred).
* Bad, because the interactive API docs that FastAPI generates would need extra work (inferred).

### A JavaScript or TypeScript web framework

* Good, because one language would cover the whole stack if the team worked in TypeScript (inferred).
* Bad, because the LP stack (PuLP and highspy) and the test tooling are Python packages.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `requirements.txt`, `app/main.py`, `app/schemas.py`, `Dockerfile`. The date is the first commit that added these files (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.
