# PaymentTerm

Satu potong dari instrumen pembayaran sebuah aktivitas.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class PaymentTerm
```

## Remarks

The only place an activity's instrument is stored: a single instrument is
one term at 100%, a split one (DP 15% + LC 85%) is one term per
instrument. The activity's own `payment_instrument` column was read only
while no term existed, so the two could disagree; migration 0052 moved it
here and 0053 dropped it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [instrument](attributes/instrument.md) | Instrumen pembayaran yang digunakan pada bagian termin ini berdasarkan `PaymentInstrument`. |
| [paid_totals](attributes/paid_totals.md) | `(currency, total)` of the installments paid so far, one per currency, never summed across. |
| [percentage](attributes/percentage.md) | Persentase porsi pembayaran untuk instrumen ini terhadap total pembayaran aktivitas. |
| [persen_ringkas](attributes/persen_ringkas.md) | Persentase tanpa nol di belakang koma, mis. "15" bukan "15.00". |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` melalui `purchasing_activity` induknya. |
| [purchasing_activity](attributes/purchasing_activity.md) | FK ke `PurchasingActivity` yang memiliki termin pembayaran ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan termin menurut `id` serta mewajibkan keunikan pasangan `purchasing_activity` dan `instrument`. |
