# account_receivable.views

Account Receivable pages: the overview, the invoice list, the aging per customer, one invoice, and the ERP sync.

## Definition

- **Type:** Module
- **Module:** Account Receivable
- **Namespace:** `account_receivable.views`

## Classes

| Class | Description |
| :--- | :--- |
| [InvoiceAge](classes/InvoiceAge/index.md) | The aging's groups, read off the open terms, so a cell of the stage heatmap opens the documents it counts. |
| [InvoiceFlag](classes/InvoiceFlag/index.md) | The rules of the watchlist, so a flag counted on the overview opens the very invoices it counts. |
| [InvoiceStage](classes/InvoiceStage/index.md) | The stage a document's latest follow-up reached, or none yet. Needs the `stage` annotation. |
| [InvoiceStatus](classes/InvoiceStatus/index.md) | Open, overdue or paid: read off what an invoice still owes today, which is not a column of its own. |

## Functions

| Function | Description |
| :--- | :--- |
| [agent](functions/agent.md) | The AR Agent block: its report as cards, its Supervisor, its Manajer and the analytics, one tab at a time. |
| [agent_figure](functions/agent_figure.md) | The rows one figure of an AR Agent card was counted from, the columns it reads highlighted. |
| [agent_stage](functions/agent_stage.md) | The documents one collection stage of one period counts, which the stages tile's proof and bar open. |
| [aging](functions/aging.md) | View untuk merender laporan aging piutang per pelanggan pada tanggal `as_of` beserta total dan tautan unduh Excel. |
| [aging_excel](functions/aging_excel.md) | The aging per customer on the date asked, every customer. |
| [ar_sync_erp](functions/ar_sync_erp.md) | Pull the invoices from ERP now. Only starts the run, which outlives this request. |
| [ar_sync_erp_status](functions/ar_sync_erp_status.md) | View JSON yang mengembalikan status terkini proses sinkronisasi ERP AR via `erp_run.status_view`. |
| [ar_sync_schedule](functions/ar_sync_schedule.md) | View untuk melihat atau memperbarui jadwal sinkronisasi otomatis ERP AR via `erp_run.schedule_view`. |
| [invoice_detail](functions/invoice_detail.md) | One document: its figures, its terms and what settled them, its flags and its follow-ups. |
| [invoice_excel](functions/invoice_excel.md) | The invoice list as the filters narrow it, every page of it. |
| [invoice_list](functions/invoice_list.md) | View untuk menampilkan halaman daftar dokumen piutang lengkap dengan toolbar filter, paginasi, dan tautan unduh Excel. |
| [invoice_rows](functions/invoice_rows.md) | The invoice table on its own, fetched a page at a time. |
| [last_pulled](functions/last_pulled.md) | When the invoices last came from ERP, by the Sync button or by the scheduled run, in local time. |
| [may](functions/may.md) | Holds `action` on one activity of the module (`rbac.FOLLOW_UPS`, `COLLECTION`, `FLAGS`), as Access Control gives it. The middleware asks the same of the route; the page asks it to draw only what will be allowed. |
| [overview](functions/overview.md) | Where the receivables stand today, what should come in next, and what in them looks wrong. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [AGES](attributes/AGES.md) | Daftar pasangan `(key, label)` kelompok umur keterlambatan piutang dari `aging_report.BUCKETS`. |
| [aging_table_spec](attributes/aging_table_spec.md) | Deklarasi `TableSpec` untuk tabel aging piutang per pelanggan berkapasitas 50 baris per halaman. |
| [CHOICES_BY_ID](attributes/CHOICES_BY_ID.md) | Batas maksimum pilihan (`100_000`) agar filter pelanggan, proyek, dan penanggung jawab tetap memilih berdasarkan ID. |
| [invoice_table_spec](attributes/invoice_table_spec.md) | Deklarasi `TableSpec` untuk tabel daftar dokumen AR beserta kolom, queryset beranotasi angka dan tahap, serta filternya. |
| [STATUSES](attributes/STATUSES.md) | Tuple pasangan `(kode, label)` pilihan status piutang (`open`, `overdue`, `due_soon`, `paid`). |
| [TOP_CUSTOMERS](attributes/TOP_CUSTOMERS.md) | Jumlah pelanggan teratas berdasarkan saldo piutang (`5`) yang ditampilkan di halaman overview AR. |
