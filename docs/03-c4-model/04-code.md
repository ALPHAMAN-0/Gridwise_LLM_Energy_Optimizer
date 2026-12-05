# C4 Level 4: Code, the core data model

This page shows the classes of the request, response and constraint models in `app/schemas.py`. It is for
developers. Only the fields the code declares are shown. The model is small, so no other code level is
needed. The C4 model treats this level as optional.

```mermaid
classDiagram
    class OptimizeRequest {
        +str scenario_id
        +list operator_notes
        +list hours
        +Battery battery
    }
    class HourEntry {
        +int hour
        +float demand_kwh
        +float solar_kwh
        +float tariff_bdt_per_kwh
    }
    class Battery {
        +float capacity_kwh
        +float initial_energy_kwh
        +float minimum_energy_kwh
        +float max_charge_kwh_per_hour
        +float max_discharge_kwh_per_hour
    }
    class OptimizeResponse {
        +str scenario_id
        +list directive_interpretation
        +list hourly_plan
        +float total_grid_kwh
        +float total_cost_bdt
        +float peak_grid_kwh
        +str plan_summary
    }
    class DirectiveInterpretation {
        +int note_index
        +bool applies
        +str directive_type
        +dict structured_adjustment
        +str explanation
    }
    class HourPlan {
        +int hour
        +float grid_kwh
        +float solar_used_kwh
        +str battery_action
        +float battery_kwh
        +float battery_energy_after_kwh
    }
    class Constraints {
        +list effective_solar
        +list floor
        +list charge_allowed
        +list discharge_allowed
        +list grid_cap
    }
    OptimizeRequest "1" *-- "24" HourEntry : hours
    OptimizeRequest "1" *-- "1" Battery : battery
    OptimizeResponse "1" *-- "1..3" DirectiveInterpretation : interprets notes
    OptimizeResponse "1" *-- "24" HourPlan : plans hours
```

## Elements

| Element | Type | Source path | Responsibility |
|---------|------|-------------|----------------|
| OptimizeRequest | Pydantic model | `app/schemas.py` | One scenario: an ID, 1 to 3 notes, 24 hours and the battery |
| HourEntry | Pydantic model | `app/schemas.py` | Forecast for one hour: demand, solar and tariff |
| Battery | Pydantic model | `app/schemas.py` | Battery capacity, starting and minimum energy, and hourly rate limits |
| OptimizeResponse | Pydantic model | `app/schemas.py` | The 200 response: interpretation, hourly plan and totals |
| DirectiveInterpretation | Pydantic model | `app/schemas.py` | The reading of one note: type, applies flag and adjustment |
| HourPlan | Pydantic model | `app/schemas.py` | One output row: grid, solar used, battery action and energy |
| Constraints | Pydantic model | `app/schemas.py` | The five 24-value arrays the optimizer and the validator use |

## Relationships

| From | To | Description | Multiplicity |
|------|----|-------------|--------------|
| OptimizeRequest | HourEntry | Holds the 24 forecast hours | 1 to 24 |
| OptimizeRequest | Battery | Describes the battery | 1 to 1 |
| OptimizeResponse | DirectiveInterpretation | One entry per operator note, in order | 1 to 1..3 |
| OptimizeResponse | HourPlan | One row per hour, 0 to 23 | 1 to 24 |

`Constraints` is built from the request and the interpretation. It is not part of the response.

**Evidence:** `app/schemas.py`, `app/directives.py`
