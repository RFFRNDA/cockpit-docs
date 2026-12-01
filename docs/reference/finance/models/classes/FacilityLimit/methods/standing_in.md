# standing_in

`{facility id: row}` of the limits in force on `day`, from `rows` (newest first).

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `FacilityLimit`

```python
def standing_in(rows, day)
```

## Remarks

The first row of each facility that is dated no later than `day`. A facility whose rows all start after `day`
has none yet.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `day` | - | - |
