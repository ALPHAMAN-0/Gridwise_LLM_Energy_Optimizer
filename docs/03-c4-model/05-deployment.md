# C4 deployment diagram: where the API Service runs

This supplementary diagram shows how the container image is built, where it is stored and where it runs.
It is for developers and operators. It is drawn from `Dockerfile`, `render.yaml`, the CI workflow and the
README. The nodes that are not in this repository are marked as such.

```mermaid
flowchart TB
    subgraph ci ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        build["<b>Image build</b><br/>[Container: Docker Buildx]<br/>Builds the linux amd64 image and runs the smoke test"]
    end
    subgraph ghcr ["GitHub Container Registry [Deployment node: registry]"]
        img["<b>Container image</b><br/>[Artifact: Docker image]<br/>Tags: the version tag, latest and the short commit SHA"]
    end
    subgraph render ["Render [Deployment node: Docker web service, free plan]"]
        svc["<b>API Service</b><br/>[Container: Python 3.13, uvicorn, one worker]<br/>Serves HTTP on the PORT that Render injects"]
    end
    subgraph dev ["Developer machine [Deployment node: Python virtual environment]"]
        local["<b>API Service</b><br/>[Container: Python 3.13, uvicorn]<br/>Runs on port 8000 for local tests"]
    end
    gemini["<b>Gemini API</b><br/>[External System]"]
    monitor["<b>Uptime monitor</b><br/>[External System: outside this repository]<br/>Calls GET /health every 5 minutes"]

    build -->|"Pushes the image using<br/>[HTTPS, workflow token]"| img
    img -->|"Pulled by image reference, or built by Render from the Dockerfile<br/>[Docker]"| svc
    svc -->|"Calls generateContent using<br/>[HTTPS]"| gemini
    local -->|"Calls generateContent using<br/>[HTTPS]"| gemini
    monitor -->|"Calls GET /health using<br/>[HTTP]"| svc

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class build,svc,local c4container
    class gemini,monitor c4external
    class img c4artifact
    style ci fill:none,stroke:#444444
    style ghcr fill:none,stroke:#444444
    style render fill:none,stroke:#444444
    style dev fill:none,stroke:#444444
```

Legend for this diagram: the dashed white box is the image artifact. Grey boxes are external systems.
The blue boxes are containers.

## Elements

| Element | Type | Where it comes from | Notes |
|---------|------|---------------------|-------|
| Image build | Container | `.github/workflows/image.yml` | Builds for linux amd64, starts the container without an API key, checks `/health` and a sample POST |
| Container image | Artifact | `Dockerfile` | Debian slim Python 3.13 base; app code only; non-root user with UID 1000 |
| GitHub Container Registry | Deployment node | `.github/workflows/image.yml` | Receives the tagged image only after the smoke test passes |
| Render | Deployment node | `render.yaml` | Free plan, Docker runtime, health check on `/health`, auto-deploy on push; the region is set in the file |
| API Service on Render | Container | `render.yaml`, `Dockerfile` | One uvicorn worker; the environment comes from the Render dashboard and the Blueprint |
| Developer machine | Deployment node | `README.md` (Quickstart) | Python 3.13 virtual environment and `uvicorn app.main:app`; not a production target |
| Gemini API | External system | `app/llm.py` | Called over HTTPS with the key in a header |
| Uptime monitor | External system | `README.md` (Deployment notes) | Not in this repository; its existence cannot be checked here |

## Notes

* Render can build the image from the repository's `Dockerfile` (Blueprint) or run the image from GHCR
  (image-backed service). Both paths are in the README. The diagram shows both as one arrow.
* Production hosting is Render. The repository does not show any other production environment.
* The image tag in the workflow is fixed (`v1.0.0`). See [arc42 §7](../02-arc42/07-deployment-view.md).

**Evidence:** `Dockerfile`, `render.yaml`, `.github/workflows/image.yml`, `README.md`
