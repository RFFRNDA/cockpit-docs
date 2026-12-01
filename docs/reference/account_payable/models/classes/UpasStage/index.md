# UpasStage

One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class UpasStage
```

## Remarks

A document has as many stages as the sheet has rows for it, each with its own dates. `settled_on` is the day the
company repaid the bank, empty while it is owed; the days a stage runs and the days left are counted when the page
is drawn, since the second changes every day. `document_status` is the Status Dokumen of the stage's own row.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | Realisasi biaya UPAS tahap ini dari rekap bank, jika tersedia. |
| [age_days](attributes/age_days.md) | Days from the start to today. Counted when asked, never stored. |
| [days_left](attributes/days_left.md) | Days from today to the due day, negative once it has passed. Counted when asked, never stored. |
| [document](attributes/document.md) | Relasi foreign key ke `FacilityUsageDocument` induk dari tahap UPAS ini. |
| [document_status](attributes/document_status.md) | Relasi opsional ke `InstrumentStatus` yang mencatat Status Dokumen tahap ini. |
| [due_on](attributes/due_on.md) | Tanggal jatuh tempo pelunasan tahap UPAS oleh perusahaan ke bank. |
| [estimated_cost](attributes/estimated_cost.md) | Estimasi biaya UPAS tahap ini dari rekap bank, jika tersedia. |
| [length_days](attributes/length_days.md) | Days from the start to the due day. |
| [settled_on](attributes/settled_on.md) | Tanggal pelunasan tahap UPAS kepada bank, atau null selama masih berjalan. |
| [settlement_amount](attributes/settlement_amount.md) | Nominal pelunasan tahap UPAS dari rekap bank, jika tersedia. |
| [started_on](attributes/started_on.md) | Tanggal mulai tahap UPAS saat bank melakukan pembayaran kepada penjual. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `UpasStage` untuk urutan tanggal mulai serta constraint `due_on >= started_on`. |
