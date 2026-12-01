# PurchaseOrderSchedule

Tracks planned vs actual dates for each workflow stage of a Purchase Order.

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class PurchaseOrderSchedule
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_date](attributes/actual_date.md) | Tanggal penyelesaian aktual tahap workflow PO yang bersifat opsional. |
| [planned_date](attributes/planned_date.md) | Tanggal target penyelesaian tahap workflow PO. |
| [po](attributes/po.md) | Relasi ForeignKey ke `PurchaseOrder` pemilik jadwal tahapan. |
| [remark](attributes/remark.md) | Catatan atau komentar terkait milestone jadwal tahap PO. |
| [stage_index](attributes/stage_index.md) | Indeks tahapan workflow pada jadwal yang dibatasi pada rentang `STAGES`. |
| [stage_name](attributes/stage_name.md) | Name of the stage this schedule is for, read from `stage_index` like `PurchaseOrder.stage`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
