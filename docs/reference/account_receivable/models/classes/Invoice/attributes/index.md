# Attributes (Invoice)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [currency](currency.md) | - | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang dokumen piutang. |
| [customer](customer.md) | - | ForeignKey opsional (`PROTECT`) ke `Customer` pemilik dokumen piutang. |
| [date](date.md) | - | DateField tanggal akuntansi dokumen di ERP sebagai acuan filter as-of date. |
| [invoice_date](invoice_date.md) | - | DateField opsional tanggal terbit invoice pada dokumen ERP. |
| [kind](kind.md) | - | CharField pilihan `Invoice.Kind` untuk jenis dokumen (`invoice`, `credit_note`, atau `entry`). |
| [move_id](move_id.md) | - | IntegerField unik ID dokumen `account_move` pada ERP. |
| [number](number.md) | - | CharField nomor dokumen piutang dari ERP. |
| [objects](objects.md) | - | Manager default `Invoice` berbasis `InvoiceQuerySet`. |
| [project](project.md) | - | ForeignKey opsional (`SET_NULL`) ke `Project` tempat baris piutang dibukukan. |
| [stage_label](stage_label.md) | - | What collecting it last reached, from the `stage` that `followups.latest_stage` annotates. A blank here read as missing data on the list, where the heatmap names the same state stage 0. |
| [stage_number](stage_number.md) | - | The number the heatmap draws for `stage_label`: 0 before any follow-up. |
