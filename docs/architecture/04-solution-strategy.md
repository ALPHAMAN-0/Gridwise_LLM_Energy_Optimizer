# 4. Solution strategy

The strategy rests on one split: the model reads language, and code does the
arithmetic and the checks. Every choice below serves the top quality goals in
[section 1](01-introduction-and-goals.md).

## Key choices

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Language and web framework | Python 3.13 with FastAPI and Pydantic v2 | Typed request models with strict validation, and a small ASGI app | [ADR-0002](../adr/0002-python-fastapi-pydantic-api.md) |
| Optimization | Linear program with PuLP, CBC solver, HiGHS fallback | The model is small and linear, so an LP is exact and fast | [ADR-0003](../adr/0003-linear-programming-optimizer.md) |
| Note interpretation | One LLM call returns an intermediate form. Code normalizes it into directives. | Models are good at reading text and poor at exact arithmetic | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) |
| Model client | Hand-written REST client over httpx, with a model and key cascade | Hard wall-clock budget and graceful degradation across models and keys (inferred from the module docstring) | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) |
| Failure handling | Layered ladder: strict LP, then elastic LP, then fallback plan. Always HTTP 200 for a well-formed request. | The judge punishes a request with no valid answer more than a slightly relaxed one | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) |
| Verification | Independent replay validator before the response | A bug in the solver cannot hide behind a matching bug in the checker | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md) |
| Persistence | None. In-memory cache of validated interpretations only. | No data needs to outlive a request, and a cache is enough for repeated scenarios | [ADR-0006](../adr/0006-docker-render-single-worker.md) |
| Deployment | Docker image on Render free plan, one worker, health check | Simple hosting for a public demo API | [ADR-0006](../adr/0006-docker-render-single-worker.md) |
| Configuration | Environment variables only, read once, with forgiving defaults | Secrets come from the platform, and a bad value never stops startup | [§8](08-crosscutting-concepts.md) |

## Structure

The code is one flat Python package, `app/`, with one module per concern. The
pipeline module is the only place that orders the stages. Each stage is a
function with a deterministic exit. See [section 5](05-building-block-view.md).

## How the strategy meets the quality goals

| Goal | Strategy element |
|------|------------------|
| Correct, optimal plans | LP solved to optimality, then recomputed closed form, then replayed |
| Always a valid answer | Fallbacks at every stage and an outer 25 second deadline |
| Time limit | Per-call and total LLM budgets, solver time limit of 5 seconds, outer deadline |
| Safe model output | Normalization and guardrails between the model and the solver |
| Secret safety | Key only in a request header, no logging of keys or URLs |
