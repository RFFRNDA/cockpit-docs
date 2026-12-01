# account_payable.services.check_no_dates

A due date written in a Check No, read when a termin is made and never guessed.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.check_no_dates`

## Remarks

Treasury types the Check No as free text, so a date in it can be anything: when a document was received, a
period, a due date. Only a date that carries the label `Jatuh Tempo` (or `JT Tempo`) and is the one date of the
text is read. A range, a second date, a year left out, or a day and month swapped reads as no date: a wrong
due date on a termin is worse than none, because the forecasts and the batch lines trust it.

No Check No of a live payment of 2026 says "cair", "pencairan" or "SCF", so no disbursement date is read.

## Functions

| Function | Description |
| :--- | :--- |
| [due_date](functions/due_date.md) | The due date `text` states, or None when it states none or more than one date. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ANY_DATE](attributes/ANY_DATE.md) | Pola regex untuk mendeteksi seluruh tanggal berformat `D/M/YY(YY)` pada teks Check No agar teks bertanggal ganda ditolak. |
| [DUE_LABEL](attributes/DUE_LABEL.md) | Pola regex untuk mengekstrak tanggal yang didahului label `Jatuh Tempo` atau `JT Tempo` dari teks Check No. |
