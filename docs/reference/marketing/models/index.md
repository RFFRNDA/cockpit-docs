# marketing.models

## Definition

- **Type:** Module
- **Module:** Marketing
- **Namespace:** `marketing.models`

## Classes

| Class | Description |
| :--- | :--- |
| [BodComment](classes/BodComment/index.md) | A BoD comment on a request to the BoD. |
| [BodRequest](classes/BodRequest/index.md) | - |
| [DocumentComment](classes/DocumentComment/index.md) | - |
| [MoM](classes/MoM/index.md) | - |
| [MoMAgenda](classes/MoMAgenda/index.md) | - |
| [Obstacle](classes/Obstacle/index.md) | - |
| [ObstacleComment](classes/ObstacleComment/index.md) | A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's. |
| [Pic](classes/Pic/index.md) | A team, division, or person without an account that can own an issue. |
| [Project](classes/Project/index.md) | - |
| [ProjectAiReport](classes/ProjectAiReport/index.md) | First app to subclass ai_core.AiReportBase (abstract) directly -- unlike localization.ProjectAiReport, which was kept standalone to avoid touching an existing table (see AI_AGENT_TARGET_ARCHITECTURE.md §5a), this is a brand new table so there's no migration risk. `payload` from the abstract base is left unused here in favor of the explicit warnings_data/insights_data columns, to keep the same query/admin ergonomics as localization.ProjectAiReport (e.g. filtering/searching a real JSONField column by name rather than reaching into a generic blob). |
| [ProjectDiscussionMessage](classes/ProjectDiscussionMessage/index.md) | Obrolan tim satu project di kartu Diskusi dashboard. |
| [PurchasingPlan](classes/PurchasingPlan/index.md) | - |
| [RelatedDocument](classes/RelatedDocument/index.md) | A project document: an uploaded file, or a link when there is no file. |
| [ShipType](classes/ShipType/index.md) | What a project builds, e.g. "Floating Dock". |
| [TaskPhase](classes/TaskPhase/index.md) | - |
| [TaskRegister](classes/TaskRegister/index.md) | - |
| [Yard](classes/Yard/index.md) | A yard or site where a project's work happens; one project may use several. |
