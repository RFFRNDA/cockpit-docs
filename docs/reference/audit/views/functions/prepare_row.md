# prepare_row

Satu `LogEntry` jadi satu :class:`LogRow`.

## Definition

- **Type:** Function
- **Namespace:** `audit.views`

```python
def prepare_row(entry)
```

## Remarks

Bukan `_prepare` -- dipakai juga dari `audit.admin` untuk halaman History
per objek di panel admin, jadi namanya publik.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entry` | - | - |
