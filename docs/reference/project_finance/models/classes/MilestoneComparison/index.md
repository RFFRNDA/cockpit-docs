# MilestoneComparison

Dataclass hasil perbandingan progres rencana dan aktual satu `CostItem` pada tanggal acuan beserta statusnya.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`

```python
class MilestoneComparison(cost_item: CostItem, target_date: datetime.date, planned_step: Optional[WorkflowNode], actual_step: Optional[WorkflowNode], planned_progress: float, actual_progress: float, progress_variance: float, status: str)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_progress](attributes/actual_progress.md) | Persentase progres aktual pada tanggal target (`float`). |
| [actual_step](attributes/actual_step.md) | Node workflow aktual yang dicapai pada tanggal target, atau `None`. |
| [cost_item](attributes/cost_item.md) | Instance `CostItem` yang dievaluasi perbandingannya. |
| [planned_progress](attributes/planned_progress.md) | Persentase progres rencana pada tanggal target (`float`). |
| [planned_step](attributes/planned_step.md) | Node workflow rencana pada tanggal target, atau `None`. |
| [progress_variance](attributes/progress_variance.md) | Selisih antara `actual_progress` dan `planned_progress`. |
| [status](attributes/status.md) | String status perbandingan progres (`'AHEAD'`, `'ON_TRACK'`, atau `'BEHIND'`). |
| [target_date](attributes/target_date.md) | Tanggal acuan (`datetime.date`) evaluasi perbandingan milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [for_date](methods/for_date.md) | Method kelas yang membangun `MilestoneComparison` untuk satu `CostItem` pada `target_date` dari `EVMSnapshot` atau status terkini. |
