# ReceivableLine

One receivable line of an invoice: a term of its payment, due on its own date.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class ReceivableLine
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount_currency](attributes/amount_currency.md) | DecimalField nilai baris piutang dalam mata uang asli dokumen (bertanda sesuai `balance`). |
| [balance](attributes/balance.md) | DecimalField nilai saldo baris piutang dalam IDR (negatif untuk credit note). |
| [date_maturity](attributes/date_maturity.md) | DateField opsional tanggal jatuh tempo termin baris piutang. |
| [invoice](attributes/invoice.md) | ForeignKey (`CASCADE`) ke `Invoice` induk baris piutang ini. |
| [line_id](attributes/line_id.md) | IntegerField unik ID baris piutang di ERP. |
| [objects](attributes/objects.md) | Manager default `ReceivableLine` berbasis `GuardedQuerySet`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan default berdasarkan `date_maturity` dan `line_id`. |
