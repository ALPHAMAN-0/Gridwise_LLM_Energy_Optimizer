# C4 model

The C4 model (by Simon Brown, see https://c4model.com) shows the architecture as a set of maps at
different zoom levels. Each level answers a different question, and a reader can stop at the level
they need.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The deployable or runnable parts and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the API Service | Developers |
| 4 | [Code](04-code.md) | The core data model (Pydantic classes) | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: build, registry, hosting, local | Developers, operators |

A container in C4 is a separately running or stored part, not a Docker container. Here the API Service
is one container. The Docker image is the way it is shipped (see [Deployment](05-deployment.md)).

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components)
   and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. The same name is used in every level, in arc42, in the ADRs and in the RTM. The names are listed in
   [arc42 §12](../02-arc42/12-glossary.md) and in the Level 2 page.
6. Only what exists. Every element and arrow is backed by code or configuration. External systems come
   from SDK or HTTP calls, environment variable names and README text.

Element names used on every page: **GridWise Energy Optimizer** (the system), **API Service** (the one
container), **API Client** and **Gemini API** (external systems), **CBC Solver** (solver binary run as a
subprocess), **Maintainer** (person who configures and deploys), and the component names on the
[Component](03-component.md) page.

**Evidence:** `app/main.py`, `app/pipeline.py`, `app/llm.py`, `Dockerfile`, `render.yaml`, `README.md`
