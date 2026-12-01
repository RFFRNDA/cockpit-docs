# Attributes (MilestoneComparison)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_progress](actual_progress.md) | `float` | Persentase progres aktual pada tanggal target (`float`). |
| [actual_step](actual_step.md) | `Optional[WorkflowNode]` | Node workflow aktual yang dicapai pada tanggal target, atau `None`. |
| [cost_item](cost_item.md) | `CostItem` | Instance `CostItem` yang dievaluasi perbandingannya. |
| [planned_progress](planned_progress.md) | `float` | Persentase progres rencana pada tanggal target (`float`). |
| [planned_step](planned_step.md) | `Optional[WorkflowNode]` | Node workflow rencana pada tanggal target, atau `None`. |
| [progress_variance](progress_variance.md) | `float` | Selisih antara `actual_progress` dan `planned_progress`. |
| [status](status.md) | `str` | String status perbandingan progres (`'AHEAD'`, `'ON_TRACK'`, atau `'BEHIND'`). |
| [target_date](target_date.md) | `datetime.date` | Tanggal acuan (`datetime.date`) evaluasi perbandingan milestone. |
