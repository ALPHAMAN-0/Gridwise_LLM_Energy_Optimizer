# 3. Context and scope

## Business context

The service sits between the judge harness (or any client) and the Gemini model.
It is a scheduling and reasoning component. It does not control any real
equipment. Its inputs are a 24-hour forecast, the battery description and up to
three operator notes. Its outputs are the interpretation and the plan.

| Partner | Exchange | Direction |
|---------|----------|-----------|
| Client or judge harness | Scenario JSON in, interpretation and plan JSON out | In and out |
| Campus operators (through the scenario) | Free-text operator notes | In |
| Gemini model | One structured-output request per planning call, JSON reply | Out and in |

## Technical context

```mermaid
flowchart LR
    Client["Client or judge harness"] -->|"HTTP JSON POST optimize-energy"| Service["GridWise FastAPI service"]
    Service -->|"HTTPS generateContent with key in header"| Gemini["Google Gemini API"]
    Service -->|"JSON plan and interpretation"| Client
    Probe["External uptime monitor (not in repo)"] -->|"HTTP GET health every 5 minutes"| Service
    Render["Render web service host"] -->|"runs container and checks health"| Service
    GHA["GitHub Actions image workflow"] -->|"push image tags"| GHCR["GitHub Container Registry"]
    GHCR -->|"image pull (optional deploy path)"| Render
```

## External interfaces

| Interface | Protocol and shape | Owner | Code |
|-----------|--------------------|-------|------|
| Health check | HTTP GET on the health path, returns `{"status":"ok"}` | This service | `app/main.py` |
| Planning | HTTP POST on the optimize path, JSON in and out | This service | `app/main.py`, `app/schemas.py` |
| Root | HTTP GET on the root path, returns a service summary | This service | `app/main.py` |
| Gemini generateContent | HTTPS POST, JSON, key in the `x-goog-api-key` header | Google | `app/llm.py` |
| Container registry | Image push over HTTPS to GHCR | GitHub | `.github/workflows/image.yml` |
| Hosting | Render Blueprint and Docker runtime, health check on the health path | Render | `render.yaml` |
| Uptime monitor | Periodic GET on the health path to keep the instance warm | External, documented only | `README.md` (Deployment notes) |

## Scope boundary

In scope: one 24-hour plan per request, the six directive types, the solver, the
replay check and the HTTP contract.

Out of scope, as the code shows: multi-day planning, real equipment control,
battery efficiency losses and self-discharge (the README lists these as model
assumptions), storage of past requests, user accounts and authentication.
