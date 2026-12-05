# 12. Glossary

## Domain terms

| Term | Meaning |
|------|---------|
| Operator note | A short free-text instruction from campus operators about today's schedule. One to three per scenario. |
| Distractor note | A note that looks like an energy note but does not constrain today's plan. It must be reported as `no_op`. |
| Directive | A structured rule derived from a note. It has a type, hours and numbers. |
| Directive type | One of six allowed kinds: `solar_reduction`, `minimum_battery_reserve`, `no_charge_window`, `no_discharge_window`, `max_grid_window`, `no_op`. |
| no_op | A note that does not change the schedule. It has `applies` false and a null adjustment. |
| Solar reduction | Usable solar is below forecast during some hours. Carried as a remaining factor. |
| Minimum battery reserve | Stored energy must stay at or above a level during some hours. |
| No charge window | The battery may not be charged during some hours. |
| No discharge window | The battery may not be discharged during some hours. |
| Max grid window | Grid import may not exceed a kWh cap in each listed hour. |
| Effective solar | Forecast solar multiplied by every applicable solar reduction, per hour. |
| Floor | The lowest allowed stored energy in each hour: the base minimum or the highest active reserve. |
| Grid cap | The highest allowed grid import in an hour, or none. |
| Tariff | Price of grid electricity per kWh in each hour, in BDT. |
| BDT | Bangladeshi taka, the currency of the cost figures. |
| kWh | Kilowatt-hour, the unit of energy. |
| Net battery flow | Charge minus discharge in one hour. The solver's only battery output. |
| End-of-day neutrality | The battery ends the day at its starting level. |
| Judge | The external harness that calls the endpoints and scores responses. |
| Public sample pack | The organisers' set of ten worked cases with reference answers. Not the hidden judge set. |
| Reference cost | The optimal total cost given in the sample pack. |
| Tolerance | The allowed difference of 0.01 for kWh and BDT comparisons. |
| Whole-hour window | Start hour included, end hour excluded. "1 PM to 3 PM" is hours 13 and 14. |

## Technical terms

| Term | Meaning |
|------|---------|
| arc42 | Architecture documentation template used for this folder. |
| ADR | Architecture Decision Record. One short file per decision. |
| RTM | Requirements traceability matrix. |
| FR, NFR | Functional and non-functional requirement identifiers. |
| LP | Linear program. A model with linear objective and constraints. |
| PuLP | Python library that builds linear programs and calls solvers. |
| CBC | COIN-OR branch and cut, an open-source solver bundled with PuLP. |
| HiGHS | Open-source solver used in-process as a fallback through highspy. |
| Warm-up solve | A tiny solve at startup that chooses the first working solver. |
| Elastic LP | A variant with penalized slack on grid caps and reserves. Used only when the strict LP is infeasible. |
| Relaxation ladder | The ordered tiers: strict LP, elastic LP, fallback plan. |
| Fallback plan | Solar first, grid for the rest, battery idle. Always valid, not optimal. |
| Emergency plan | The fallback plan built when the request deadline passes. |
| Replay validator | Independent checker that replays a plan hour by hour against the rules. |
| Intermediate form | The reading a model returns: clock times, percentages with a direction, reserve values with a unit. Code converts it. |
| Normalization | Deterministic conversion of the intermediate form into hours, factors and kWh. |
| Guardrails | Checks on each interpreted entry. Invalid entries become `no_op`. |
| Re-ask | One second model call that lists the problems found in the first answer. |
| Model cascade | Ordered list of models tried when one fails. |
| Key rotation | Trying the next Gemini key when one fails. |
| Thinking level | Setting sent to a Gemini model that controls how much it reasons before answering. |
| Gemini | Google's family of large language models, reached through the REST API. |
| GHCR | GitHub Container Registry, where the image is published. |
| Render Blueprint | A `render.yaml` file that declares the hosted service. |
| Health check | A GET on the health path that the host uses to see whether the service is alive. |
| Uptime monitor | An external service that pings the health path to keep an instance awake. |
| Docs as code | Keeping documentation as Markdown in the repository and changing it in the same pull request as the code. |
