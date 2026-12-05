# 4. Solution strategy

This section gives the main technology and structure choices and how they meet the quality goals in
[section 1](01-introduction-and-goals.md).

The strategy rests on one split: the model reads language, and code does the arithmetic and the checks.

## Key choices

| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Language and web framework | Python 3.13 with FastAPI and Pydantic v2 | Typed request models with strict validation, and a small ASGI app | [ADR-0002](../04-adr/0002-python-fastapi-pydantic-api.md) |
| Optimization | Linear program with PuLP, CBC solver, HiGHS as the in-process fallback | The model is small and linear, so an LP is exact and fast | [ADR-0003](../04-adr/0003-linear-programming-optimizer.md) |
| Note interpretation | One model call returns an intermediate form. Code normalizes it into directives. | Models are good at reading text and poor at exact arithmetic | [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) |
| Model provider and client | Google Gemini over a hand-written REST client (httpx), with a model and key cascade under one time budget | A hard wall-clock budget and graceful degradation across models and keys | [ADR-0007](../04-adr/0007-gemini-model-and-key-cascade.md), [ADR-0004](../04-adr/0004-llm-as-intermediate-form-interpreter.md) |
| Failure handling | Layered ladder: strict LP, then elastic LP, then fallback plan. HTTP 200 for every well-formed request. | The judge punishes a request with no valid answer more than a slightly relaxed one | [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) |
| Verification | Independent replay validator before the response | A bug in the solver cannot hide behind a matching bug in the checker | [ADR-0005](../04-adr/0005-always-answer-degradation-ladder.md) |
| Persistence | None. In-memory cache of validated interpretations only. | No data needs to outlive a request, and a cache is enough for repeated scenarios | [ADR-0006](../04-adr/0006-docker-render-single-worker.md) |
| Deployment | Docker image on the Render free plan, one worker, health check | Simple hosting for a public demo API | [ADR-0006](../04-adr/0006-docker-render-single-worker.md) |
| Configuration | Environment variables only, read once, with forgiving defaults | Secrets come from the platform, and a bad value never stops startup | [§8](08-crosscutting-concepts.md#configuration) |

## Structure

The code is one flat Python package, `app/`, with one module per concern. The pipeline module is the
only place that orders the stages. Each stage is a function with a deterministic exit. See
[section 5](05-building-block-view.md) and the [C4 Level 3 component view](../03-c4-model/03-component.md).

## How the strategy meets the quality goals

| Goal | Strategy element |
|------|------------------|
| Correct, optimal plans | LP solved to optimality, then closed-form recomputation, then an independent replay |
| Always a valid answer | Fallbacks at every stage, and an outer 25 second deadline |
| Time limit | Per-call and total model budgets, a 5 second solver limit, and the outer deadline |
| Safe model output | Normalization and guardrails between the model and the solver |
| Secret safety | The key goes only in a request header. Logs carry no keys, URLs or bodies. |

**Evidence:** `app/pipeline.py`, `app/optimizer.py`, `app/interpreter.py`, `app/llm.py`, `app/config.py`, `app/validator.py`, `README.md` (Architecture, Reliability)
