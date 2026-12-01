# VendorPriceHistory

Log of unit price changes over time for a specific component-vendor mapping.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class VendorPriceHistory
```

## Remarks

Append-only and the only place a matrix price is kept. Several rows may
share a date; the one written last is the price of that date.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | - |
| [currency](attributes/currency.md) | - |
| [effective_date](attributes/effective_date.md) | - |
| [matrix](attributes/matrix.md) | - |
| [unit_price](attributes/unit_price.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
