# GridWise LLM Energy Optimizer: documentation index

This folder holds the design documentation for the service. The code, the
configuration and the tests in the repository are the source of truth. These
documents describe them and must be kept in step with them.

Reconstructed from the code on 2026-12-05 (docs-as-code set).

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). Start with the [arc42 index](architecture/README.md). |
| [adr/](adr/README.md) | Architecture Decision Records. Each file records one significant decision, its context and its consequences. The [ADR index](adr/README.md) lists them all. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix. Maps each functional (FR) and non-functional (NFR) requirement to its design, its code and its tests. |

The top-level [README.md](../README.md) of the repository is the user-facing guide:
quickstart, API reference, configuration and deployment steps.

## Docs as code

These rules apply to every change in this repository.

1. **Docs live in the repo, next to the code.** They are plain Markdown files under `docs/`.
2. **Diagrams are Mermaid.** Diagrams are written as Mermaid code blocks so that GitHub renders them. Do not add image files for diagrams that Mermaid can draw.
3. **Docs change in the same pull request as the code they describe.** A change to an endpoint, a configuration variable, a module boundary or a deployment step updates the matching page in the same pull request.
4. **New architectural decisions get a new ADR.** Write the next number from the [ADR index](adr/README.md). Use [template.md](adr/template.md).
5. **Accepted ADRs are never rewritten.** If a decision changes, write a new ADR that supersedes the old one, and change the old status to `superseded by ADR-NNNN`.
6. **The traceability matrix gets a row for every new requirement.** Give it the next free `FR-` or `NFR-` ID, link its design, name its code and its tests, and set its status.
7. **No secrets in docs.** Name environment variables, but never write their values.
