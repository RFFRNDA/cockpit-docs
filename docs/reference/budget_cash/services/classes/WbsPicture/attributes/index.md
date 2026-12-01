# Attributes (WbsPicture)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [every](every.md) | `WbsFill` | Objek `WbsFill` yang mencatat keterisian kolom pada seluruh node WBS proyek. |
| [field_rows](field_rows.md) | - | Property daftar pasangan `(ipp_field, every_field)` dari `ipp.fields` dan `every.fields`. |
| [gapped](gapped.md) | - | Property daftar `IppWbsLine` yang memiliki minimal satu kesenjangan data WBS. |
| [gapped_cb](gapped_cb.md) | `Decimal` | Property total current budget dari baris-baris IPP yang memiliki kesenjangan data WBS. |
| [ipp](ipp.md) | `WbsFill` | Objek `WbsFill` yang mencatat keterisian kolom pada node WBS yang memegang baris IPP. |
| [lines](lines.md) | `list[IppWbsLine]` | Daftar seluruh `IppWbsLine` milik proyek. |
| [total_cb](total_cb.md) | `Decimal` | Property total current budget dari seluruh `IppWbsLine` proyek. |
