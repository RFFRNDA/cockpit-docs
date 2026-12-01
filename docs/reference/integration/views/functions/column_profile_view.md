# column_profile_view

Return profiling statistics for a single column as JSON.

## Definition

- **Type:** Function
- **Namespace:** `integration.views`

```python
def column_profile_view(request, db_name, table_name, column_name)
```

## Remarks

Profil yang tersimpan dan masih dalam TTL dikembalikan apa adanya — nol
query ke ClickHouse. Kalau belum ada atau sudah basi, kolom itu (satu
kolom saja) diprofil ulang lalu disimpan. ``?refresh=1`` memaksa hitung
ulang.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `db_name` | - | - |
| `table_name` | - | - |
| `column_name` | - | - |
