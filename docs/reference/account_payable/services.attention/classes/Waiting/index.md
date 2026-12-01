# Waiting

One row of the attention table, whichever source it came from.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.attention`

```python
class Waiting(key: str, number: str, vendor: str, amount: Decimal | None, currency: str, day: date | None, voucher: str, why: str, action: str, entry_id: int | None, since: datetime | None, batch_id: int | None = None, obligo_id: int | None = None, href: str = '', vendors: tuple[Vendor, Vendor] | None = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action](attributes/action.md) | - |
| [amount](attributes/amount.md) | - |
| [batch_id](attributes/batch_id.md) | - |
| [currency](attributes/currency.md) | - |
| [day](attributes/day.md) | - |
| [entry_id](attributes/entry_id.md) | - |
| [href](attributes/href.md) | - |
| [key](attributes/key.md) | - |
| [number](attributes/number.md) | - |
| [obligo_id](attributes/obligo_id.md) | - |
| [since](attributes/since.md) | - |
| [vendor](attributes/vendor.md) | - |
| [vendors](attributes/vendors.md) | - |
| [voucher](attributes/voucher.md) | - |
| [why](attributes/why.md) | - |
