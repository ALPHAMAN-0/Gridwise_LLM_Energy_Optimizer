---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The service makes several design choices that shape its behaviour: the language and framework, the optimizer, how the language model is used, the failure policy and the hosting setup. Some of these choices are visible only in code comments and README prose. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture includes a new ADR in the same commit (or pull request), and the [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (design sections) and commit `e218254`. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which is now this file. Decisions made before this record are in [ADR-0002](0002-python-fastapi-pydantic-api.md) to [ADR-0007](0007-gemini-model-and-key-cascade.md). See the [ADR index](README.md). MADR: https://adr.github.io/madr/
