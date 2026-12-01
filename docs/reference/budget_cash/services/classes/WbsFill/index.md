# WbsFill

Dataclass rekap keterisian seluruh kolom WBS (`fields`) terhadap total node (`total`).

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class WbsFill(total: int, fields: list[FieldFill])
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar objek `FieldFill` untuk tiap kolom WBS yang dievaluasi. |
| [total](attributes/total.md) | Jumlah total node WBS pada kelompok yang dievaluasi. |
