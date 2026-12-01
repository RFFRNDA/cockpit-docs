# ClickHouseTable

Represents a table (or view) inside a ClickHouse database.

## Definition

- **Type:** Class
- **Namespace:** `integration.models`
- **Bases:** `models.Model`

```python
class ClickHouseTable
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan metadata tabel yang diisi otomatis saat baris pertama kali disimpan. |
| [database](attributes/database.md) | Relasi ForeignKey ke model ClickHouseDatabase pemilik tabel dengan penghapusan cascade. |
| [engine](attributes/engine.md) | Nama engine tabel ClickHouse sepanjang maksimal 255 karakter yang boleh dikosongkan. |
| [is_temporary](attributes/is_temporary.md) | Penanda boolean apakah tabel pada ClickHouse bersifat temporary dengan default False. |
| [is_view](attributes/is_view.md) | Penanda boolean apakah entitas tabel pada ClickHouse merupakan view dengan default False. |
| [name](attributes/name.md) | Nama tabel atau view pada ClickHouse sepanjang maksimal 255 karakter. |
| [row_count](attributes/row_count.md) | Jumlah baris pada tabel ClickHouse bertipe BigIntegerField dengan nilai default nol. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan unique_together pada database dan name serta label verbose tunggal dan jamak untuk model ClickHouseTable. |
