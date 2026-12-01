# import_recap

Read the `.xlsx` `source` and save it as the recap of `facility` as of `as_of` (a day that is not after today); returns what happened, `result.errors` holding `(Excel row or None, why)` for each problem, and nothing is saved then.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.facility_usage_import`

```python
def import_recap(source, facility, as_of, user) -> RecapResult
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `source` | - | - |
| `facility` | - | - |
| `as_of` | - | - |
| `user` | - | - |
