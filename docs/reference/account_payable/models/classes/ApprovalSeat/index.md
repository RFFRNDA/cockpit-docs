# ApprovalSeat

Where the people who hold `role` stand among the columns of the payment approval matrix, from the left.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ApprovalSeat
```

## Remarks

The order is the lead's to set and is the same for every batch, so it is a row per role here, not a column of
the batch or of `Role`, which every app shares. A role with no row stands after those that have one. Whoever
finalizes is the last column whatever is written here. A person with several roles stands where the lowest of
their positions says.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [position](attributes/position.md) | - |
| [role](attributes/role.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
