# 7. Deployment view

## Build

The image is built from the `Dockerfile` in the repository root.

1. Start from the Debian slim Python 3.13 base image. Debian is required because
   the bundled CBC binary is glibc-linked.
2. Install the pinned packages from `requirements.txt`.
3. Copy only the `app/` folder. The Dockerfile never copies the whole build
   context, so a local env file cannot end up in an image layer.
4. Create a non-root user with UID 1000 and switch to it.
5. Run a build-time CBC smoke solve. A broken solver fails the build.
6. Expose port 8000. The container health check calls the health path with a
   plain Python request, because the slim image has no curl.
7. Start uvicorn with one worker. The start command honours the `PORT` variable.

## Continuous integration

`.github/workflows/image.yml` runs on pushes to `main`, on version tags that
start with `v`, and on manual dispatch.

```mermaid
flowchart TD
    Push["Push to main or v tag"] --> Build["Build linux amd64 image"]
    Build --> Run["Run container with no API key"]
    Run --> Health{"Health answers ok within 60 s?"}
    Health -->|"no"| Fail["Workflow fails, nothing is pushed"]
    Health -->|"yes"| Post["POST public sample 1 and expect HTTP 200 with 24 plan rows"]
    Post -->|"fails"| Fail
    Post -->|"passes"| Push2["Push tags v1.0.0, latest and sha short to GHCR"]
```

The workflow does not run the pytest suite. Tests run only where a developer runs
them. See [section 11](11-risks-and-technical-debt.md).

## Run locally

| Method | Steps | Source |
|--------|-------|--------|
| Python virtual environment | Create a Python 3.13 venv, install `requirements.txt`, copy the env example to a local env file, start uvicorn on port 8000 | `README.md` (Quickstart), `.env.example` |
| Docker image from GHCR | Pull the tagged image and run it with the key passed as a variable | `README.md` (Run with Docker) |
| Docker image built locally | Build with the linux amd64 platform, run with an env file | `README.md` (Run with Docker), `Dockerfile` |

## Hosting on Render

`render.yaml` is a Render Blueprint. It declares one free web service with the
Docker runtime, the `Dockerfile` in the root, the health path for health checks,
and automatic deploy on push.

```mermaid
flowchart LR
    Dev["Developer pushes to main"] --> Repo["GitHub repository"]
    Repo -->|"Blueprint build from Dockerfile"| Svc["Render web service"]
    Svc --> Ext["Public HTTPS URL"]
    Mon["External uptime monitor"] -->|"GET health path every 5 minutes"| Svc
```

The README also describes an image-backed service that pulls the GHCR image
instead of building from the repository.

## Environment variables

Names and defaults come from `app/config.py`. Values are never written in the
repository. On Render, the key is typed into the dashboard.

| Name | Default when unset | Set in Render blueprint | Purpose |
|------|--------------------|-------------------------|---------|
| GEMINI_API_KEYS | none | Yes, secret, value not stored in the file | Comma-separated Gemini keys |
| GEMINI_API_KEY | none | No | Single-key name, merged with the list above |
| GEMINI_MODELS | three Gemini model ids, in order | Yes, same as default | Model cascade order |
| GEMINI_THINKING_LEVEL | low | Yes, low | Thinking level sent to the model. An empty value sends no thinking config. |
| LLM_CALL_TIMEOUT_S | 7 | Yes, 7 | Timeout for one model HTTP call |
| LLM_TOTAL_BUDGET_S | 18 | Yes, 14 (differs from the default) | Wall-clock budget for all model attempts in one request |
| LLM_MAX_CONCURRENCY | 4 | Yes, 4 | Maximum model calls in flight across requests |
| CACHE_SIZE | 512 | Yes, 512 | Maximum cached interpretations |
| PORT | 8000 | Injected by Render | Port the server binds inside the container |
| LOG_LEVEL | INFO | Yes, INFO | Log level |

Bad or out-of-range values fall back to the default. They never stop startup.

## Deployment constraints

- One worker only, because the cache and the warmed-up solver live in memory.
- Free instances sleep when idle. The README describes an external monitor that
  pings the health path every 5 minutes. That monitor is not in this repository.
- The free plan has 512 MB of memory, as stated in the README.
