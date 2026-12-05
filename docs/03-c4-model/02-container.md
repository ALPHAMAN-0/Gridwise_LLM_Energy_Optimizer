# C4 Level 2: Container, inside GridWise Energy Optimizer

This diagram zooms into the system box. It shows the one container that serves requests, the solver
binary that it starts, and the external systems around them. It is for technical readers.

The service has no database container. Its only state is an in-memory cache inside the API Service.
The Docker image is not a container in the C4 sense. It is the form in which the API Service is shipped
(see [Deployment](05-deployment.md)).

```mermaid
flowchart TB
    client["<b>API Client</b><br/>[External System]<br/>Posts scenarios and reads plans"]
    gemini["<b>Gemini API</b><br/>[External System]<br/>Returns a structured reading of each note"]

    subgraph boundary ["GridWise Energy Optimizer [Software System]"]
        api["<b>API Service</b><br/>[Container: Python 3.13, FastAPI, uvicorn with one worker]<br/>Validates requests, plans the 24 hours and always returns a valid plan"]
        cbc["<b>CBC Solver</b><br/>[Container: bundled binary run as a subprocess]<br/>Solves the linear program for each planning tier"]
    end

    client -->|"Calls POST /optimize-energy and GET /health using<br/>[HTTP, JSON]"| api
    api -->|"Requests a JSON reading of the notes using<br/>[HTTPS, JSON]"| gemini
    api -->|"Starts for each solve using<br/>[subprocess, temporary files]"| cbc

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class client,gemini c4external
    class api,cbc c4container
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| API Client | External system | Any HTTP client | Calls the two endpoints |
| Gemini API | External system | Google Generative Language REST API | Reads the notes and returns JSON |
| API Service | Container | Python 3.13, FastAPI, uvicorn (one worker) | Routes, validation, interpretation, planning, replay and fallback |
| CBC Solver | Container | CBC binary bundled with PuLP, run as a subprocess | Solves the LP when it can run in the container |

The HiGHS solver is not a separate container. It runs inside the API Service as a library (highspy)
when CBC is not usable. See [Component](03-component.md).

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| API Client | API Service | Calls `POST /optimize-energy` and `GET /health` | HTTP, JSON |
| API Service | Gemini API | Requests a JSON reading of up to three notes, in one call per request | HTTPS, JSON, `x-goog-api-key` header |
| API Service | CBC Solver | Starts a solve; the model is written to and the solution read from temporary files | subprocess, temporary files |

**Evidence:** `app/main.py`, `app/llm.py`, `app/optimizer.py` (solver order and time limit), `Dockerfile` (CMD and worker count), `requirements.txt`
