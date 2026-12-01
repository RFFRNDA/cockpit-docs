# ClickHouseColumn

Metadata for a column in a ClickHouse table.

## Definition

- **Type:** Class
- **Namespace:** `integration.models`
- **Bases:** `models.Model`

```python
class ClickHouseColumn
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [compression_codec](attributes/compression_codec.md) | Nama codec kompresi kolom pada ClickHouse yang boleh kosong atau null. |
| [created_at](attributes/created_at.md) | Waktu pembuatan metadata kolom yang diisi otomatis saat baris pertama kali disimpan. |
| [default_expression](attributes/default_expression.md) | Ekspresi nilai default kolom pada ClickHouse yang boleh kosong atau null. |
| [is_primary_key](attributes/is_primary_key.md) | Penanda boolean apakah kolom merupakan bagian dari primary key tabel ClickHouse dengan default False. |
| [name](attributes/name.md) | Nama kolom pada tabel ClickHouse sepanjang maksimal 255 karakter. |
| [table](attributes/table.md) | Relasi ForeignKey ke model ClickHouseTable pemilik kolom dengan penghapusan cascade. |
| [type](attributes/type.md) | Tipe data kolom pada ClickHouse sepanjang maksimal 255 karakter. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan unique_together pada table dan name serta label verbose tunggal dan jamak untuk model ClickHouseColumn. |
