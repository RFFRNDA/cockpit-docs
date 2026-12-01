# FieldFill

Dataclass ringkasan tingkat keterisian satu kolom WBS di ERP terhadap jumlah total node.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class FieldFill(key: str, label: str, filled: int, total: int, one_date: bool = False)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [filled](attributes/filled.md) | Jumlah node WBS yang telah mengisi kolom tersebut. |
| [key](attributes/key.md) | Kunci pengenal kolom WBS (misalnya `'plan'` atau `'progress'`). |
| [label](attributes/label.md) | Label tampilan kolom WBS dalam bahasa Indonesia. |
| [one_date](attributes/one_date.md) | Penanda boolean khusus jadwal rencana jika seluruh node memiliki satu tanggal mulai yang sama. |
| [state](attributes/state.md) | Every node, no node, or some: no percentage line is drawn here, that is the lead's call. |
| [total](attributes/total.md) | Jumlah seluruh node WBS yang dievaluasi pada kelompok ini. |
