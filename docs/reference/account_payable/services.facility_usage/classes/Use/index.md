# Use

One document or BTD that the bank lists under a facility.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage`
- **Bases:** `NamedTuple`

```python
class Use
```

## Remarks

`since` is the day it was issued or disbursed (None: it was there from the start) and `until` the day it was repaid
(None: it is not repaid). `amount` is None when the list leaves it empty.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [since](attributes/since.md) | - |
| [until](attributes/until.md) | - |
