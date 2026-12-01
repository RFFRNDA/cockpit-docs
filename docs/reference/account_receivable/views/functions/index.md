# Functions (account_receivable.views)

| Function | Description |
| :--- | :--- |
| [agent](agent.md) | The AR Agent block: its report as cards, its Supervisor, its Manajer and the analytics, one tab at a time. |
| [agent_figure](agent_figure.md) | The rows one figure of an AR Agent card was counted from, the columns it reads highlighted. |
| [agent_stage](agent_stage.md) | The documents one collection stage of one period counts, which the stages tile's proof and bar open. |
| [aging](aging.md) | View untuk merender laporan aging piutang per pelanggan pada tanggal `as_of` beserta total dan tautan unduh Excel. |
| [aging_excel](aging_excel.md) | The aging per customer on the date asked, every customer. |
| [ar_sync_erp](ar_sync_erp.md) | Pull the invoices from ERP now. Only starts the run, which outlives this request. |
| [ar_sync_erp_status](ar_sync_erp_status.md) | View JSON yang mengembalikan status terkini proses sinkronisasi ERP AR via `erp_run.status_view`. |
| [ar_sync_schedule](ar_sync_schedule.md) | View untuk melihat atau memperbarui jadwal sinkronisasi otomatis ERP AR via `erp_run.schedule_view`. |
| [invoice_detail](invoice_detail.md) | One document: its figures, its terms and what settled them, its flags and its follow-ups. |
| [invoice_excel](invoice_excel.md) | The invoice list as the filters narrow it, every page of it. |
| [invoice_list](invoice_list.md) | View untuk menampilkan halaman daftar dokumen piutang lengkap dengan toolbar filter, paginasi, dan tautan unduh Excel. |
| [invoice_rows](invoice_rows.md) | The invoice table on its own, fetched a page at a time. |
| [last_pulled](last_pulled.md) | When the invoices last came from ERP, by the Sync button or by the scheduled run, in local time. |
| [may](may.md) | Holds `action` on one activity of the module (`rbac.FOLLOW_UPS`, `COLLECTION`, `FLAGS`), as Access Control gives it. The middleware asks the same of the route; the page asks it to draw only what will be allowed. |
| [overview](overview.md) | Where the receivables stand today, what should come in next, and what in them looks wrong. |
