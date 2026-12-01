# Problem

One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`

```python
class Problem(row: int | None, number: str, code: str, entry: int | None = None, reason: str = '')
```

## Remarks

`number` is the payment number the row carries and `entry` the AP its payment belongs to, when it has one.`reason` is why the sync holds the payment (`HeldErpPayment.reason`) when `code` is 'held'.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | - |
| [entry](attributes/entry.md) | - |
| [number](attributes/number.md) | - |
| [reason](attributes/reason.md) | - |
| [row](attributes/row.md) | - |
