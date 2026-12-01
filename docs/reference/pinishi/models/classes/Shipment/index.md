# Shipment

Satu pengiriman dari sebuah batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class Shipment
```

## Remarks

Ada batch yang datang sekali dan ada yang dicicil, dan yang dicicil tidak
bisa dinyatakan oleh satu kolom tanggal: "Shipment 1 tiba September,
Shipment 2 masih rencana" butuh dua tanggal rencana dan dua tanggal tiba.

This is the only place an arrival is recorded: a batch delivered at once
has one shipment. The batch's own `actual_end` column answered the same
question for batches without rows here and was dropped in 0053.

Yang TIDAK bisa dijawab tabel ini: berapa banyak barang yang sudah datang.
Tidak ada kolom kuantitas di mana pun, jadi "1 dari 2" berarti satu
pengiriman dari dua, bukan separuh volumenya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_date](attributes/actual_date.md) | - |
| [chain_percent](attributes/chain_percent.md) | - |
| [has_arrived](attributes/has_arrived.md) | - |
| [is_overdue](attributes/is_overdue.md) | - |
| [note](attributes/note.md) | - |
| [planned_date](attributes/planned_date.md) | - |
| [procurement_path](attributes/procurement_path.md) | - |
| [project_id](attributes/project_id.md) | - |
| [purchasing_plan](attributes/purchasing_plan.md) | - |
| [seq](attributes/seq.md) | - |
| [stage_now](attributes/stage_now.md) | - |
| [use_label](attributes/use_label.md) | How the line under a batch target and the AI comparison name this shipment's own use date. |
| [used_date](attributes/used_date.md) | - |
| [used_target_date](attributes/used_target_date.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [days_late](methods/days_late.md) | Days `used_date` is behind `today` while the goods have not arrived, else 0. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
