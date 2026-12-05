---
status: accepted
date: 2026-09-18
decision-makers: project maintainers
---

# Ship as a Docker image on Render with one worker and no database

## Context and Problem Statement

The judge needs a public HTTPS endpoint with a health check. The solver needs a glibc-based system, and the image must be reproducible. The free hosting plan has 512 MB of memory and sleeps when idle (README). No data needs to outlive a request, and the only shared state is a cache of validated interpretations and a warmed-up solver choice. How should the service be packaged and hosted?

## Decision Drivers

* A public endpoint with a health check
* A glibc-based runtime for the bundled CBC solver
* Memory limit of 512 MB on the free plan

## Considered Options

* Debian slim Python image on Render's free Docker runtime, one uvicorn worker, no database
* Alpine-based image
* Several workers per instance
* A shared database for the cache
* Serverless functions

## Decision Outcome

Chosen option: "Debian slim Python image on Render's free Docker runtime, one uvicorn worker, no database", because it is simple to host, the solver runs, and no requirement needs cache data to persist.

The image is a Debian slim Python image that runs as a non-root user and performs a build-time CBC smoke solve. The container runs one uvicorn worker. Render hosts the image on its free Docker runtime, declared by the Blueprint in `render.yaml`. The service stores no data in a database; the cache lives in process memory. The CI workflow publishes the image to GHCR only after a smoke test passes.

### Consequences

* Good, because the image is reproducible and checked before it is published.
* Good, because hosting is declared in the repository, so a new environment is one Blueprint away.
* Good, because there is no database to secure or migrate.
* Bad, because one worker means no horizontal scaling.
* Bad, because the cache is lost on restart, so repeated scenarios cost a model call again after a restart.
* Bad, because free instances sleep, so the first request can be slow.

### Confirmation

`Dockerfile` sets a non-root user (UID 1000), a build-time CBC smoke solve and `--workers 1`. `render.yaml` declares the free plan and the `/health` check. `.github/workflows/image.yml` runs the container without an API key and posts a sample before it pushes.

## Pros and Cons of the Options

### Alpine-based image

* Good, because the image is smaller.
* Bad, because the bundled CBC binary is glibc-linked and does not run on musl. The `Dockerfile` comment records this failure.

### Several workers per instance

* Good, because it uses more CPU cores.
* Bad, because the cache and the warm solver would be duplicated in each process. The README says one worker is used on purpose.

### A shared database for the cache

* Good, because the cache would be shared across instances and survive restarts.
* Bad, because it adds a service, credentials and a schema to manage (inferred).

### Serverless functions

* Good, because they scale to zero with no idle management.
* Bad, because every call would start cold and repeat the solver warm-up (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Dockerfile`, `render.yaml`, `.github/workflows/image.yml`, `README.md` (Deployment notes). The date is the first commit that added `Dockerfile` and `render.yaml` (2026-09-18). The original reasoning was not recorded; points marked (inferred) are reconstructed.
