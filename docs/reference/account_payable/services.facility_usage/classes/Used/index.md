# Used

What a facility has used on a day: `amount`, or None with the `reason` it is not worked out, and how many of the`Use`s that hold the limit have no amount, so are not in it. `as_of` is the day of the newest list that was read, None where it is not known (`used` reads no list).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage`
- **Bases:** `NamedTuple`

```python
class Used
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [as_of](attributes/as_of.md) | - |
| [reason](attributes/reason.md) | - |
| [uncounted](attributes/uncounted.md) | - |
| [uncounted_why](attributes/uncounted_why.md) | - |
| [why](attributes/why.md) | `reason` as a sentence, and '' for a facility that has an amount. |

## Methods

| Method | Description |
| :--- | :--- |
| [remaining](methods/remaining.md) | What is left of `limit` (the amount of the row in force), negative when the bank lists more than the limit, and None while `amount` is not worked out. |
