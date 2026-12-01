# monitoring.models

## Definition

- **Type:** Module
- **Module:** Monitoring
- **Namespace:** `monitoring.models`

## Classes

| Class | Description |
| :--- | :--- |
| [Category](classes/Category/index.md) | - |
| [CategoryStage](classes/CategoryStage/index.md) | - |
| [ProcessStage](classes/ProcessStage/index.md) | - |
| [ProgressReport](classes/ProgressReport/index.md) | - |
| [ShipElement](classes/ShipElement/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [initialize_lifecycles](functions/initialize_lifecycles.md) | Give every element in `elements` that has no stage yet the stages of its category, in `order`. |
| [with_latest_completed_stage](functions/with_latest_completed_stage.md) | Annotate a ShipElement queryset so latest_completed_stage needs no query per row. |
