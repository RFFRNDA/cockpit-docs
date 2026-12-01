# WbsPicture

Dataclass gambaran keterisian data WBS untuk baris IPP dan seluruh node proyek beserta daftar baris yang memiliki celah data.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class WbsPicture(ipp: WbsFill, every: WbsFill, lines: list[IppWbsLine])
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [every](attributes/every.md) | Objek `WbsFill` yang mencatat keterisian kolom pada seluruh node WBS proyek. |
| [field_rows](attributes/field_rows.md) | Property daftar pasangan `(ipp_field, every_field)` dari `ipp.fields` dan `every.fields`. |
| [gapped](attributes/gapped.md) | Property daftar `IppWbsLine` yang memiliki minimal satu kesenjangan data WBS. |
| [gapped_cb](attributes/gapped_cb.md) | Property total current budget dari baris-baris IPP yang memiliki kesenjangan data WBS. |
| [ipp](attributes/ipp.md) | Objek `WbsFill` yang mencatat keterisian kolom pada node WBS yang memegang baris IPP. |
| [lines](attributes/lines.md) | Daftar seluruh `IppWbsLine` milik proyek. |
| [total_cb](attributes/total_cb.md) | Property total current budget dari seluruh `IppWbsLine` proyek. |
