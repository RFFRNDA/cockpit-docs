# FacilityPayment

The facility an LC or SKBDN is paid by drawing on: its `PaymentMethod` draws on a facility exactly when it has this.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class FacilityPayment
```

## Remarks

Kept apart from the method so that cash, which has nothing to say about a facility, leaves no empty column. PROTECT:
deleting a facility would leave the documents drawn on it with no way of paying.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [facility](attributes/facility.md) | Relasi foreign key ke `finance.Facility` yang digunakan oleh metode pembayaran ini. |
| [method](attributes/method.md) | Relasi one-to-one ke `PaymentMethod` yang memilih penarikan fasilitas. |
