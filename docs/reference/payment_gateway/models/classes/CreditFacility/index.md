# CreditFacility

A vendor's credit line. Usage is the approved financing drawn on it and not yet repaid.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.models`
- **Bases:** `models.Model`

```python
class CreditFacility
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bank_name](attributes/bank_name.md) | Nama bank penyedia fasilitas kredit bagi vendor. |
| [interest_rate](attributes/interest_rate.md) | Persentase suku bunga tahunan yang berlaku pada fasilitas kredit. |
| [limit_amount](attributes/limit_amount.md) | Batas maksimal plafon kredit yang tersedia pada fasilitas ini. |
| [used_amount](attributes/used_amount.md) | Properti yang menjumlahkan approved_amount dari pembiayaan PO dan invoice berstatus DRAWING_STATUSES pada fasilitas ini. |
| [vendor_name](attributes/vendor_name.md) | Nama vendor pemilik fasilitas kredit. |
