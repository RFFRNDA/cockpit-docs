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
| [column](attributes/column.md) | - |
| [refreshed_at](attributes/refreshed_at.md) | - |
| [stats](attributes/stats.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
