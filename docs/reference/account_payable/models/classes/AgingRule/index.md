# AgingRule

From `starts_on` until the next row starts, an AP received in that stretch ages from `column`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class AgingRule
```

## Remarks

Treasury moved the start of aging from the day it received the document to the voucher date on a day this table is
told: one row for the new rule, and the rule before it ends where the new one starts. A row has no end of its own,
so rows can neither overlap nor leave a gap, and two rows on one day are refused, since neither reader breaks a
tie. The day an AP is compared with is
the day treasury received it, not its voucher day: every ERP AP has the first and 846 of 54,741 payments lack the
second, and a document received after the change belongs to the new rule whatever its voucher says. An AP received
before the first row, one with no received day, and an empty table age from the day treasury received it
(`DEFAULT_FIELD`), so a table without rows changes nothing; to age from the receipt day again after a voucher rule,
add a row for `received`. A rule that holds from the beginning starts on `0001-01-01`, the first day there is.
`APEntry.aging_start` reads the rows in Python and `aging_start_sql` in SQL; `COLUMN_FIELDS` is the one place that
says which `APEntry` field each choice means, and no other code names the two fields to age.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [column](attributes/column.md) | Field pilihan kolom acuan umur AP (`received` atau `voucher`) yang berlaku sejak tanggal `starts_on`. |
| [COLUMN_FIELDS](attributes/COLUMN_FIELDS.md) | Pemetaan pilihan `AgingRule.Column` ke nama field tanggal pada `APEntry` (`treasury_received_date` atau `voucher_date`). |
| [DEFAULT_FIELD](attributes/DEFAULT_FIELD.md) | Nama field tanggal bawaan (`'treasury_received_date'`) ketika tidak ada `AgingRule` yang mencakup tanggal penerimaan AP. |
| [starts_on](attributes/starts_on.md) | Tanggal unik mulai berlakunya aturan penentuan kolom awal perhitungan umur AP pada baris ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [field_for](methods/field_for.md) | The `APEntry` field an AP received on `received` ages from; the received day without one or without a rule. |
| [timeline](methods/timeline.md) | `[(starts_on, column)]`, oldest first, one read kept for `AGING_RULES_TTL`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Column` | Enum `TextChoices` yang mendefinisikan pilihan kolom awal perhitungan umur AP (`RECEIVED` dan `VOUCHER`). |
