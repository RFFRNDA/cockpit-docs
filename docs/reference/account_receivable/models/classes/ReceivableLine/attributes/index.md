# Attributes (ReceivableLine)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount_currency](amount_currency.md) | - | DecimalField nilai baris piutang dalam mata uang asli dokumen (bertanda sesuai `balance`). |
| [balance](balance.md) | - | DecimalField nilai saldo baris piutang dalam IDR (negatif untuk credit note). |
| [date_maturity](date_maturity.md) | - | DateField opsional tanggal jatuh tempo termin baris piutang. |
| [invoice](invoice.md) | - | ForeignKey (`CASCADE`) ke `Invoice` induk baris piutang ini. |
| [line_id](line_id.md) | - | IntegerField unik ID baris piutang di ERP. |
| [objects](objects.md) | - | Manager default `ReceivableLine` berbasis `GuardedQuerySet`. |
