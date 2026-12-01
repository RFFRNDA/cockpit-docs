# EVMSnapshot

Cumulative planned value, earned value and cost of one cost item up to a date.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class EVMSnapshot
```

## Remarks

Per item only. A WBS figure is the sum of its items' snapshots; a WBS-level
row next to them was counted twice by any rollup that read both.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | DecimalField opsional biaya aktual kumulatif (AC) hingga `snapshot_date`. |
| [actual_milestone](attributes/actual_milestone.md) | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` milestone aktual yang dicapai pada tanggal snapshot. |
| [cost_item](attributes/cost_item.md) | ForeignKey (`CASCADE`) ke `CostItem` pemilik snapshot EVM ini. |
| [earned_value](attributes/earned_value.md) | DecimalField opsional nilai hasil (EV) kumulatif hingga `snapshot_date`. |
| [milestone_status](attributes/milestone_status.md) | Property yang membandingkan urutan `actual_milestone` terhadap `planned_milestone` menjadi `'ON_TRACK'`, `'AHEAD'`, atau `'BEHIND'`. |
| [planned_milestone](attributes/planned_milestone.md) | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` milestone rencana pada tanggal snapshot. |
| [planned_value](attributes/planned_value.md) | DecimalField nilai rencana (PV) kumulatif hingga `snapshot_date`. |
| [snapshot_date](attributes/snapshot_date.md) | DateField tanggal penanda periode pencatatan snapshot EVM. |
| [updated_by](attributes/updated_by.md) | ForeignKey opsional (`SET_NULL`) ke model user yang memperbarui snapshot. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menghitung `planned_value`, `earned_value`, `actual_cost`, serta milestone rencana dan aktual dari riwayat `WorkflowTask` sebelum menyimpan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan berdasarkan `snapshot_date` dan keunikan pasangan `cost_item` dan `snapshot_date`. |
