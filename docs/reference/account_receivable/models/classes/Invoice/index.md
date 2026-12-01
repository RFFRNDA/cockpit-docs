# Invoice

A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked by hand (an opening balance, a manual entry, a receipt not matched to an invoice). One that ERP no longer holds as posted, or an entry that no longer owes anything, is deleted by the sync.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Invoice
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [currency](attributes/currency.md) | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang dokumen piutang. |
| [customer](attributes/customer.md) | ForeignKey opsional (`PROTECT`) ke `Customer` pemilik dokumen piutang. |
| [date](attributes/date.md) | DateField tanggal akuntansi dokumen di ERP sebagai acuan filter as-of date. |
| [invoice_date](attributes/invoice_date.md) | DateField opsional tanggal terbit invoice pada dokumen ERP. |
| [kind](attributes/kind.md) | CharField pilihan `Invoice.Kind` untuk jenis dokumen (`invoice`, `credit_note`, atau `entry`). |
| [move_id](attributes/move_id.md) | IntegerField unik ID dokumen `account_move` pada ERP. |
| [number](attributes/number.md) | CharField nomor dokumen piutang dari ERP. |
| [objects](attributes/objects.md) | Manager default `Invoice` berbasis `InvoiceQuerySet`. |
| [project](attributes/project.md) | ForeignKey opsional (`SET_NULL`) ke `Project` tempat baris piutang dibukukan. |
| [stage_label](attributes/stage_label.md) | What collecting it last reached, from the `stage` that `followups.latest_stage` annotates. A blank here read as missing data on the list, where the heatmap names the same state stage 0. |
| [stage_number](attributes/stage_number.md) | The number the heatmap draws for `stage_label`: 0 before any follow-up. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Kelas `TextChoices` jenis dokumen piutang ERP (`INVOICE`, `CREDIT_NOTE`, `ENTRY`). |
| `Meta` | Konfigurasi urutan default terbaru dulu berdasarkan `-date` dan `-move_id`. |
