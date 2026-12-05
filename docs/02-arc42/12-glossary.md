# 12. Glossary

This section defines the domain terms, the technical terms and the acronyms used in these docs. The
names are sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. One short file per decision, in the [ADR folder](../04-adr/README.md). |
| API Client | Any program that calls the endpoints. In the competition this is the judge harness. |
| API Service | The one container of the system: a Python FastAPI process run by uvicorn with one worker. See [C4 Level 2](../03-c4-model/02-container.md). |
| arc42 | The architecture documentation template used in this folder. |
| BDT | Bangladeshi taka, the currency of the cost figures. |
| C4 model | A set of architecture diagrams at four zoom levels (context, container, component, code). See the [C4 pages](../03-c4-model/README.md). |
| CBC | COIN-OR branch and cut, an open-source solver bundled with PuLP. It runs as a subprocess. |
| Constraint Builder | The module that folds the validated directives into five 24-value arrays. |
| Container (C4) | A separately running or stored part of the system. It is not a Docker container. |
| Directive | A structured rule derived from a note. It has a type, hours and numbers. |
| Directive type | One of six allowed kinds: `solar_reduction`, `minimum_battery_reserve`, `no_charge_window`, `no_discharge_window`, `max_grid_window`, `no_op`. |
| Distractor note | A note that looks like an energy note but does not constrain today's plan. It must be reported as `no_op`. |
| Effective solar | Forecast solar multiplied by every applicable solar reduction, per hour. |
| Elastic LP | A variant of the LP with penalized slack on grid caps and reserves. It is used only when the strict LP is infeasible. |
| Emergency plan | The fallback plan built when the request deadline passes. |
| End-of-day neutrality | The battery ends the day at its starting level. |
| Fallback plan | Solar first, grid for the rest, battery idle. Always valid, not optimal. |
| Floor | The lowest allowed stored energy in each hour: the base minimum or the highest active reserve. |
| FR, NFR | Functional and non-functional requirement identifiers, as used in the [RTM](../05-rtm/README.md). |
| Gemini | Google's family of large language models, reached through the REST API. |
| GHCR | GitHub Container Registry, where the image is published. |
| Grid cap | The highest allowed grid import in an hour, or none. |
| Guardrails | Checks on each interpreted entry. Invalid entries become `no_op`. |
| Health check | A GET on the health path that the host uses to see whether the service is alive. |
| HiGHS | Open-source solver used in-process as a fallback through highspy. |
| Intermediate form | The reading a model returns: clock times as written, percentages with a direction, reserve values with a unit. Code converts it. |
| Interpretation cache | The in-memory least-recently-used cache of validated readings. |
| Judge | The external harness that calls the endpoints and scores the responses. |
| Key rotation | Trying the next Gemini key when one attempt fails. |
| kWh | Kilowatt-hour, the unit of energy. |
| LP | Linear program. A model with a linear objective and linear constraints. |
| MADR | Markdown Architectural Decision Records, the ADR format used here (version 4). |
| Max grid window | A directive type that caps grid import in kWh per hour during the listed hours. |
| Model cascade | The ordered list of models tried when one fails. |
| Net battery flow | Charge minus discharge in one hour. The solver's only battery output. |
| no_op | A note that does not change the schedule. It has `applies` false and a null adjustment. |
| Normalization | Deterministic conversion of the intermediate form into hours, factors and kWh. |
| Operator note | A short free-text instruction from campus operators about today's schedule. One to three per scenario. |
| Public sample pack | The organisers' set of ten worked cases with reference answers. It is not the hidden judge set. |
| PuLP | Python library that builds linear programs and calls solvers. |
| Re-ask | A second model call that lists the problems found in the first answer. |
| Reference cost | The optimal total cost given in the sample pack. |
| Relaxation ladder | The ordered tiers: strict LP, elastic LP, fallback plan. |
| Render Blueprint | The `render.yaml` file that declares the hosted service. |
| Replay validator | The independent checker that replays a plan hour by hour against the rules. |
| Reserve | A `minimum_battery_reserve` directive: stored energy must stay at or above a level during some hours. |
| RTM | Requirements traceability matrix: each requirement traced to its design, code and tests. See the [RTM](../05-rtm/README.md). |
| Solar reduction | A directive type: usable solar is below the forecast during some hours. It is carried as a remaining factor. |
| Tariff | The price of grid electricity per kWh in each hour, in BDT. |
| Thinking level | The setting sent to a Gemini model that controls how much it reasons before it answers. |
| Tolerance | The allowed difference of 0.01 for kWh and BDT comparisons. |
| Uptime monitor | An external service that pings the health path to keep an instance awake. It is not in this repository. |
| Warm-up solve | A tiny solve at startup that chooses the first solver that works. |
| Whole-hour window | Start hour included, end hour excluded. "1 PM to 3 PM" is hours 13 and 14. |
