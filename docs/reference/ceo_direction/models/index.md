# ceo_direction.models

Model data arah strategis CEO, laporan progres, tahapan proses, serta komentar dan balasan.

## Definition

- **Type:** Module
- **Module:** CEO Direction
- **Namespace:** `ceo_direction.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CeoComment](classes/CeoComment/index.md) | Model komentar CEO terhadap satu elemen arah strategis. |
| [CommentReply](classes/CommentReply/index.md) | Model balasan terhadap satu CeoComment. |
| [ProcessStage](classes/ProcessStage/index.md) | Model tahapan siklus proses pada satu StrategicDirection. |
| [ProgressReport](classes/ProgressReport/index.md) | Model laporan progres berkala pada satu StrategicDirection. |
| [StrategicDirection](classes/StrategicDirection/index.md) | Model inisiatif atau arah strategis beserta jadwal rencana, realisasi, anggaran, kesiapan, dan status kesehatannya. |

## Functions

| Function | Description |
| :--- | :--- |
| [initialize_lifecycles](functions/initialize_lifecycles.md) | Create the lifecycle stages of every element in `elements` that has none: one read, then writes for those only. |
| [latest_report_progress](functions/latest_report_progress.md) | Cumulative progress of the latest of `reports`, 0 when there is none. |
| [with_latest_completed_stage](functions/with_latest_completed_stage.md) | Annotate a StrategicDirection queryset so latest_completed_stage needs no query per row. |
| [with_progress](functions/with_progress.md) | Annotate a StrategicDirection queryset so `progress` needs no query per row. |
