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
| [amount](attributes/amount.md) | Nominal uang yang dibayarkan pada termin cicilan ini. |
| [currency](attributes/currency.md) | Mata uang pembayaran berdasarkan pilihan `Currency` dengan bawaan `IDR`. |
| [paid_on](attributes/paid_on.md) | Tanggal dilakukannya pembayaran cicilan. |
| [payment_term](attributes/payment_term.md) | FK ke `PaymentTerm` tujuan dari pembayaran cicilan ini. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` melalui `payment_term` induknya. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan cicilan menurut `paid_on` lalu `id` dan membatasi `amount` harus lebih besar dari nol. |
