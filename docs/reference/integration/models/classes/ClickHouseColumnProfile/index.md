# ClickHouseColumnProfile

Persisted profiling statistics for a ClickHouse column.

## Definition

- **Type:** Class
- **Namespace:** `integration.models`
- **Bases:** `models.Model`

```python
class ClickHouseColumnProfile
```

## Remarks

The ``stats`` JSON stores the same keys returned by ``profile_table``:
row_count, null_count, null_percent, distinct_count, duplicate_percent,
min, max, average, freshness.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [column](attributes/column.md) | Relasi OneToOneField ke model ClickHouseColumn pemilik profil statistik dengan penghapusan cascade. |
| [refreshed_at](attributes/refreshed_at.md) | Waktu pembaruan terakhir profil kolom yang diperbarui otomatis setiap kali disimpan. |
| [stats](attributes/stats.md) | Field JSON dengan default dict untuk menyimpan statistik profiling per kolom ClickHouse. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Menetapkan label verbose tunggal dan jamak untuk model ClickHouseColumnProfile. |
