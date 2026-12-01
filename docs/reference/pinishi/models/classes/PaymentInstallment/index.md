# PaymentInstallment

One payment made toward a payment term (DP 20%, LC 80%, ...).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class PaymentInstallment
```

## Remarks

A term is often paid in parts, so each part is its own row: the amount and
the date of every payment stay readable, and adding one never overwrites
another.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [currency](attributes/currency.md) | - |
| [paid_on](attributes/paid_on.md) | - |
| [payment_term](attributes/payment_term.md) | - |
| [project_id](attributes/project_id.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
