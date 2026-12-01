# Functions (ceo_direction.models)

| Function | Description |
| :--- | :--- |
| [initialize_lifecycles](initialize_lifecycles.md) | Create the lifecycle stages of every element in `elements` that has none: one read, then writes for those only. |
| [latest_report_progress](latest_report_progress.md) | Cumulative progress of the latest of `reports`, 0 when there is none. |
| [with_latest_completed_stage](with_latest_completed_stage.md) | Annotate a StrategicDirection queryset so latest_completed_stage needs no query per row. |
| [with_progress](with_progress.md) | Annotate a StrategicDirection queryset so `progress` needs no query per row. |
