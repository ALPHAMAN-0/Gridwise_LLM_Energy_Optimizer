# 3. Context and scope

This section describes the system's place among its partners and the interfaces it uses, and where its
responsibility stops.

## Business context

The service sits between the judge harness (or any client) and the Gemini model. It is a scheduling and
reasoning component. It does not control any real equipment. Its inputs are a 24-hour forecast, the
battery description and up to three operator notes. Its outputs are the interpretation and the plan.

| Partner | What it sends to the system | What it gets back |
|---------|-----------------------------|-------------------|
| API Client (judge harness or any client) | A scenario: forecast, battery and notes, as JSON | The interpretation of each note and the hourly plan, as JSON |
| Campus operators (through the scenario) | Free-text operator notes | Nothing directly. Their notes are read and reported back to the API Client. |
| Gemini model | A prompt with the notes and a response schema | A JSON reading of each note |

## Technical context

| Interface | Protocol and format | Channel |
|-----------|---------------------|---------|
| Planning endpoint | HTTP `POST /optimize-energy`, JSON in and out | Inbound, from the API Client |
| Health endpoint | HTTP `GET /health`, returns `{"status":"ok"}` | Inbound, from the host and the API Client |
| Root endpoint | HTTP `GET /`, returns a short service summary | Inbound |
| Gemini generateContent | HTTPS `POST`, JSON, key in the `x-goog-api-key` header. The endpoint is set in code, and only the model names and keys are configured. | Outbound, to Gemini |
| LP solver | Subprocess (CBC) or in-process library (HiGHS) | Local |
| Container registry | Image push over HTTPS to GitHub Container Registry | Outbound, from CI |
| Hosting | Render Blueprint and Docker runtime, health check on `/health` | Managed by the host |
| Uptime monitor | Periodic `GET /health` to keep the instance warm | External, documented in the README only |

The diagrams are on the [C4 model pages](../03-c4-model/README.md): the system context is
[C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Scope boundary

In scope: one 24-hour plan per request, the six directive types, the solver, the replay check and the
HTTP contract.

Out of scope, as the code shows: multi-day planning, real equipment control, battery efficiency losses
and self-discharge (the README lists these as model assumptions), storage of past requests, user accounts
and authentication.

**Evidence:** `app/main.py`, `app/llm.py`, `app/optimizer.py`, `render.yaml`, `.github/workflows/image.yml`, `README.md` (API reference, Deployment notes, Known limitations)
