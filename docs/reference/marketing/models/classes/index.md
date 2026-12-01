# Classes (marketing.models)

| Class | Description |
| :--- | :--- |
| [BodComment](BodComment/index.md) | A BoD comment on a request to the BoD. |
| [BodRequest](BodRequest/index.md) | - |
| [DocumentComment](DocumentComment/index.md) | - |
| [MoM](MoM/index.md) | - |
| [MoMAgenda](MoMAgenda/index.md) | - |
| [Obstacle](Obstacle/index.md) | - |
| [ObstacleComment](ObstacleComment/index.md) | A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's. |
| [Pic](Pic/index.md) | A team, division, or person without an account that can own an issue. |
| [Project](Project/index.md) | - |
| [ProjectAiReport](ProjectAiReport/index.md) | First app to subclass ai_core.AiReportBase (abstract) directly -- unlike localization.ProjectAiReport, which was kept standalone to avoid touching an existing table (see AI_AGENT_TARGET_ARCHITECTURE.md §5a), this is a brand new table so there's no migration risk. `payload` from the abstract base is left unused here in favor of the explicit warnings_data/insights_data columns, to keep the same query/admin ergonomics as localization.ProjectAiReport (e.g. filtering/searching a real JSONField column by name rather than reaching into a generic blob). |
| [ProjectDiscussionMessage](ProjectDiscussionMessage/index.md) | Obrolan tim satu project di kartu Diskusi dashboard. |
| [PurchasingPlan](PurchasingPlan/index.md) | - |
| [RelatedDocument](RelatedDocument/index.md) | A project document: an uploaded file, or a link when there is no file. |
| [ShipType](ShipType/index.md) | What a project builds, e.g. "Floating Dock". |
| [TaskPhase](TaskPhase/index.md) | - |
| [TaskRegister](TaskRegister/index.md) | - |
| [Yard](Yard/index.md) | A yard or site where a project's work happens; one project may use several. |
