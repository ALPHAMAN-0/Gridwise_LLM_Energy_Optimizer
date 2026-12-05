# 1. Introduction and goals

## Purpose

GridWise is an HTTP service built for the BUP CSE Fest 2026 preliminary round, an
LLM-assisted energy scheduling challenge. A campus has grid supply, rooftop solar
and a battery. For the next 24 hours the service receives:

- the forecast for each hour: demand, solar output and grid tariff;
- the battery description: capacity, starting level, minimum level and rate limits;
- one to three free-text operator notes that may change the day's operating rules.

The service returns two things. The first is a machine-checkable reading of each
note. The second is a low-cost hourly plan for grid, solar and battery that obeys
every energy rule and every directive it accepted.

Source: `ProblemSet/BUP_CSE_FEST_2026_Preliminary_Problem_Statement_GridWise_LLM.pdf`
sections 01 and 02, and `README.md`.

## Key features

- **Note interpretation with an LLM.** One Gemini call reads all notes and returns
  an intermediate form. Code turns that form into the six allowed directive types.
- **Deterministic guardrails.** Every interpreted entry is checked. Invalid entries
  are demoted to `no_op`. One re-ask is attempted first.
- **Cost-optimal schedule.** A 24-hour linear program minimizes grid cost under
  energy balance, battery, solar, rate, window and grid-cap rules.
- **Independent replay.** A second implementation of the rules checks every plan
  before it is returned.
- **Always a valid answer.** If the model is down, every note is reported as
  `no_op` and the solver still plans the day. If the solver cannot plan, a safe
  fallback plan is returned.
- **Strict request validation.** Malformed input gets HTTP 400, and a battery state
  that can never be valid gets HTTP 422.

## Top quality goals

| Priority | Goal | Why it matters | Where it is addressed |
|----------|------|----------------|------------------------|
| 1 | Correct and cost-optimal plans | The judge scores interpretation and cost against a reference | [§5](05-building-block-view.md), [ADR-0003](../adr/0003-linear-programming-optimizer.md) |
| 2 | Always a valid, well-formed answer | A request that fails scores nothing | [ADR-0005](../adr/0005-always-answer-degradation-ladder.md), [§6](06-runtime-view.md) |
| 3 | Answer within the time limit | The judge fails any request that takes 30 s or more | [§10](10-quality-requirements.md) |
| 4 | Safe handling of the model output | Model output is untrusted and must not reach the solver unchecked | [ADR-0004](../adr/0004-llm-as-intermediate-form-interpreter.md) |
| 5 | Secrets stay out of code, logs and responses | The Gemini key is a credential | [§8](08-crosscutting-concepts.md) |

## Stakeholders

| Role | Interest |
|------|----------|
| Competition judges | Run the public contract on hidden scenarios. Need exact field names, status codes and valid plans. Source: problem statement section 06. |
| Repository maintainers | Build, run, change and document the service. |
| Campus operators (as described in the problem statement) | Write the operator notes. The notes are synthetic in this round. |
| Participants reading the repository | Need an accurate picture of the design and its limits. |
