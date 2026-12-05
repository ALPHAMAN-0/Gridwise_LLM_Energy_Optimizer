# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. This record introduces the ADR format in this repository, so its date is the date the docs set was written.

## Context

The service makes several design choices that shape its behaviour: the language and
framework, the optimizer, how the model is used, the failure policy and the hosting
setup. Some of these choices are visible only in code comments and README prose.
Reviewers and future maintainers need a stable place to find why each choice was
made, and a way to change a choice without losing the reasoning.

## Decision

We record architecture decisions as short Markdown files in `docs/adr/`, using the
Nygard format from adr.github.io. Each file is numbered, has a status, and is never
rewritten once accepted. A changed decision gets a new record that supersedes the
old one.

## Alternatives Considered

### Alternative 1: Keep decisions only in the README
- **Pros**: One file to read. No extra folder.
- **Cons**: The README mixes user guidance with design reasoning. Changes to design
  leave no history of what was replaced.
- **Why not**: The README already covers how the service works. Decisions need their
  own records with status and consequences (inferred).

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Drifts from the code. Not reviewed with code changes.
- **Why not**: The docs-as-code rule keeps docs in the same pull request as the code (inferred).

## Consequences

### Positive
- Each design choice has one place to find its reasons and its trade-offs.
- Changes to design are reviewed with the code that implements them.

### Negative
- Authors must write a record for each significant change. This adds some work.

### Risks
- Records can fall out of date if authors skip them. The rules in
  [docs/README.md](../README.md) ask for a record in every relevant pull request.
