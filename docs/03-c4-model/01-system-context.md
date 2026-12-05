# C4 Level 1: System context, GridWise Energy Optimizer

This diagram shows the one-box system, the people who work with it and the external systems it calls.
It is for everyone. The API Client is the judge harness or any other program that posts a 24-hour
scenario and reads the plan.

```mermaid
flowchart TB
    maint(["<b>Maintainer</b><br/>[Person]<br/>Configures, deploys and changes the service"])
    client["<b>API Client</b><br/>[External System]<br/>Posts a 24-hour scenario and reads the plan"]
    sys["<b>GridWise Energy Optimizer</b><br/>[Software System]<br/>Turns operator notes and a 24-hour forecast into a validated hourly plan"]
    gemini["<b>Gemini API</b><br/>[External System: Google Generative Language API]<br/>Reads operator notes and returns a structured reading"]

    client -->|"Posts scenarios and reads plans using<br/>[HTTP, JSON]"| sys
    sys -->|"Asks for a structured reading of the notes using<br/>[HTTPS, JSON]"| gemini
    maint -->|"Configures environment variables and deploys using<br/>[Render, Git]"| sys

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class maint c4person
    class sys c4system
    class client,gemini c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Maintainer | Person | Git and the Render dashboard | Sets environment variables such as the Gemini keys, and deploys the service |
| API Client | External system | Any HTTP client (the judge harness in the competition) | Sends a scenario and reads the interpretation and the plan |
| GridWise Energy Optimizer | Software system | Python 3.13, FastAPI | Interprets up to three operator notes and plans one 24-hour schedule |
| Gemini API | External system | Google Generative Language REST API | Returns the JSON reading of each operator note |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| API Client | GridWise Energy Optimizer | Posts scenarios and reads plans | HTTP, JSON |
| GridWise Energy Optimizer | Gemini API | Asks for a structured reading of the notes | HTTPS, JSON, key in the `x-goog-api-key` header |
| Maintainer | GridWise Energy Optimizer | Configures environment variables and deploys | Render, Git |

The operators who write the notes appear only in the request body, through the API Client. They do not
use the system directly. The [business context](../02-arc42/03-context-and-scope.md) lists them.

**Evidence:** `app/main.py`, `app/llm.py` (endpoint and header), `render.yaml`, `README.md`
