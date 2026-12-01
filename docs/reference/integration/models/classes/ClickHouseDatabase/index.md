# ClickHouseDatabase

Represents a ClickHouse logical database (excluding system databases).

## Definition

- **Type:** Class
- **Namespace:** `integration.models`
- **Bases:** `models.Model`

```python
class ClickHouseDatabase
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan metadata database yang diisi otomatis saat baris pertama kali disimpan. |
| [name](attributes/name.md) | Nama unik database logis ClickHouse sepanjang maksimal 255 karakter. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan label verbose tunggal dan jamak untuk model ClickHouseDatabase. |
