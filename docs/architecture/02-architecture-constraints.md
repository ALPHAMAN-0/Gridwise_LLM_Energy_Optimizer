# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Python 3.13 runtime | Container base image is the Debian slim Python 3.13 image. Local quickstart requires Python 3.13. | `Dockerfile`, `README.md` |
| Exact dependency pins | Runtime pins are exact versions, for example FastAPI 0.141.1, PuLP 3.3.2, highspy 1.15.1 and httpx 0.28.1. | `requirements.txt` |
| Debian-based image | The CBC binary bundled with PuLP is glibc-linked and does not run on Alpine. | `Dockerfile`, `requirements.txt` |
| Single worker | The interpretation cache and the warmed-up solver live in process memory. The container runs one uvicorn worker. | `Dockerfile` |
| No database | The code has no database driver and no schema. State is an in-memory cache. | `app/` (no database module) |
| Judge time limit | The judge fails a request at 30 seconds. The service uses a 25 second internal deadline. | `README.md`, `app/main.py` |
| Fixed API contract | Endpoint names and field names must match the problem statement exactly. | `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf` section 06, `app/schemas.py` |
| Tolerance 0.01 | Float comparisons use the judge tolerance of 0.01 for kWh and BDT. | `app/schemas.py`, `README.md` |
| Gemini REST API | The model is reached over HTTPS with a REST call. The key goes in a request header. | `app/llm.py` |
| Hosting limits | The Render free plan has 512 MB of memory and sleeps when idle. | `render.yaml`, `README.md` |
| Model quota | Gemini free-tier keys have per-minute and per-day limits. Keys from one Google Cloud project share one quota. | `README.md`, `.env.example` |
| Directive vocabulary | Exactly six directive types exist. | `app/schemas.py`, problem statement section 04 |

## Organisational constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Competition deliverable | The project is a preliminary-round submission. | `README.md`, problem statement |
| Public synthetic data | Scenarios and notes are synthetic. No live campus, billing or personal data is used. | Problem statement, first page |
| Public repository | The source is public on GitHub. Secrets must never be committed. | `README.md`, `.gitignore` |
| Container registry and CI | Images are built and pushed to GHCR by GitHub Actions. | `.github/workflows/image.yml` |
| AI assistance | The README states that an AI coding assistant helped with implementation. The team states it owns the design. | `README.md` (Credits) |

## Conventions

| Convention | Detail | Source |
|------------|--------|--------|
| Pydantic models at the boundary | Request and response shapes are Pydantic v2 models. | `app/schemas.py` |
| Configuration in one module | Environment variables are read only in `app/config.py`. | `app/config.py` docstring |
| No secret values in code or docs | Only variable names appear in `.env.example`. | `.env.example` |
| Every step has a deterministic exit | Each pipeline stage returns a result or a safe default. | `README.md` (Architecture) |
| Docs in Markdown with Mermaid | See [docs index](../README.md). | `docs/README.md` |
