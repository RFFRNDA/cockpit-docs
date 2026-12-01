# ceo_direction.models

## Definition

- **Type:** Module
- **Module:** CEO Direction
- **Namespace:** `ceo_direction.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CeoComment](classes/CeoComment/index.md) | - |
| [CommentReply](classes/CommentReply/index.md) | - |
| [ProcessStage](classes/ProcessStage/index.md) | - |
| [ProgressReport](classes/ProgressReport/index.md) | - |
| [StrategicDirection](classes/StrategicDirection/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [initialize_lifecycles](functions/initialize_lifecycles.md) | Create the lifecycle stages of every element in `elements` that has none: one read, then writes for those only. |
| [latest_report_progress](functions/latest_report_progress.md) | Cumulative progress of the latest of `reports`, 0 when there is none. |
| [with_latest_completed_stage](functions/with_latest_completed_stage.md) | Annotate a StrategicDirection queryset so latest_completed_stage needs no query per row. |
| [with_progress](functions/with_progress.md) | Annotate a StrategicDirection queryset so `progress` needs no query per row. |
