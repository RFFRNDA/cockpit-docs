# used_by_facility

`{facility id: Utilization}` on `day` for the facilities that have a limit in force on it, `rows` being the`FacilityLimit` rows, newest first, of which `FacilityLimit.standing_in` picks those.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.facility_usage`

```python
def used_by_facility(rows, day)
```

## Remarks

One query for each kind of list however many facilities there are: the lines of all of them are read together.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `day` | - | - |
