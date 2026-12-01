# PaymentPreview

The ERP payments a row writes out (`shown`), and how many the AP has in all (`total`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class PaymentPreview
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [more](attributes/more.md) | - |
| [shown](attributes/shown.md) | - |
| [total](attributes/total.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [capped](methods/capped.md) | At most `count` of `shown`, with `total` kept so `more` counts the payments cut here too. |
