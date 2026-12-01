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
| [more](attributes/more.md) | Properti yang menghitung jumlah pembayaran tambahan yang tidak termuat pada `shown` (`total - len(shown)`). |
| [shown](attributes/shown.md) | Daftar `ErpPayment` awal yang ditampilkan pada ringkasan baris. |
| [total](attributes/total.md) | Jumlah total `ErpPayment` yang dimiliki AP terkait. |

## Methods

| Method | Description |
| :--- | :--- |
| [capped](methods/capped.md) | At most `count` of `shown`, with `total` kept so `more` counts the payments cut here too. |
