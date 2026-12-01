# file_report

Save `report` on this direction with its cumulative progress, the increment applied and clamped to 0-100.

## Definition

- **Type:** Method
- **Namespace:** `ceo_direction.models`
- **Class:** `StrategicDirection`

```python
def file_report(report)
```

## Remarks

The direction row is locked first, so two reports filed together are
applied one after the other instead of both starting from the same number.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `report` | - | - |
