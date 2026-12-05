# ADR-0006: Ship as a Docker image on Render with one worker and no database

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is "unknown" because the repository does not show it.

## Context

The judge needs a public HTTPS endpoint with a health check. The solver needs a
glibc-based system, and the image must be reproducible. The free hosting plan has
512 MB of memory and sleeps when idle (README). No data needs to outlive a request,
and the only shared state is a cache of validated interpretations and a warmed-up
solver choice.

## Decision

We package the service as a Debian slim Python image that runs as a non-root user
and performs a build-time CBC smoke solve. We run one uvicorn worker. We host the
image on Render's free Docker runtime, declared by a Render Blueprint in
`render.yaml`. We store no data in a database. The cache lives in process memory.
The CI workflow publishes the image to GHCR only after a smoke test passes.

## Alternatives Considered

### Alternative 1: Alpine-based image
- **Pros**: Smaller image.
- **Cons**: The bundled CBC binary is glibc-linked and does not run on musl.
- **Why not**: The Dockerfile comment records this failure.

### Alternative 2: Several workers per instance
- **Pros**: Uses more CPU cores.
- **Cons**: The cache and the warm solver would be duplicated per process.
- **Why not**: The README says the free instance has 512 MB and one worker is used on purpose.

### Alternative 3: A shared database for the cache
- **Pros**: Shared across instances and across restarts.
- **Cons**: Adds a service, credentials and a schema to manage.
- **Why not**: (inferred) No requirement needs cache data to persist, and the code has no database layer.

### Alternative 4: Serverless functions
- **Pros**: Scales to zero with no idle management.
- **Cons**: Cold starts on every call, and the solver warm-up would repeat.
- **Why not**: (inferred) The repository is built around one long-lived process.

## Consequences

### Positive
- The image is reproducible and checked before it is published.
- Hosting is declared in the repository, so a new environment is one Blueprint away.
- No database to secure or migrate.

### Negative
- One worker means no horizontal scaling.
- The cache is lost on restart. Repeated scenarios cost a model call again after a restart.
- Free instances sleep, so the first request can be slow.

### Risks
- A cold start can exceed the judge's time limit. The README relies on an external
  monitor that is not in this repository.
- The Dockerfile pins the base image by tag, not by digest.
