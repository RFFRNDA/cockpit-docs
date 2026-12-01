# AppliedTies

What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class AppliedTies
```

## Remarks

`covered` counts the installments posted payments also paid.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [covered](attributes/covered.md) | Jumlah installment tambahan yang ikut dilunasi oleh kelebihan nominal pembayaran berstatus posted. |
| [resize](attributes/resize.md) | Kode status hasil penyesuaian ukuran installment sisa (`RESIZED`, `REMAINDER`, atau salah satu `RESIZE_*`). |
| [resized_to](attributes/resized_to.md) | Nominal baru installment sisa yang disesuaikan atau dibuat, atau None jika ukuran tidak diubah. |
| [tied](attributes/tied.md) | Jumlah pasangan pembayaran dan installment baru yang berhasil ditautkan dalam satu pemanggilan `apply_ties`. |
