# warehouse.views

The pages of the warehouse module: stock on hand, the check before a PR, stock moves, and goods received (GR).

## Definition

- **Type:** Module
- **Module:** Warehouse
- **Namespace:** `warehouse.views`

## Remarks

Every page shows the IM4 reads cron stores (`source.snapshot`, `source.receipts`, `review.counts`) and computes in`warehouse.stock`;
only Movements reads its moves from IM4 in the request. Nothing is written anywhere. Reading the module is the only
permission it has (`MODULES`), because no page changes data.

## Functions

| Function | Description |
| :--- | :--- |
| [check](functions/check.md) | The materials a project needs, and where each can come from before a PR goes out. |
| [classes](functions/classes.md) | Every work group name's lead-time class and component type; a holder of `rbac.CLASSES` confirms them here. |
| [classes_confirm](functions/classes_confirm.md) | Confirm one name's class and component as given; the page it came from opens again, filters kept. |
| [insight](functions/insight.md) | The Warehouse Agent's block: its report over the three tabs, its Supervisor and its Manajer, one tab open. Only the Supervisor tab reads IM4 (what moved since its note), and a failure there leaves its sentences and the tabs on the page (`agent_panel._WarehouseLedger.moved_since`). |
| [material](functions/material.md) | One material of one project from its need to the goods received (`project` and `for_material`, as`links.material_path` builds them): every PR line the MRP names for it, the quotations and PO lines raised on those, the receipts of the PO lines, and how their quantities reconcile. |
| [moves](functions/moves.md) | Recent stock moves, of every project or of one (`project`), or the whole history of one holding: `project` with`for_material` (`links.holding_path`). |
| [receipts](functions/receipts.md) | Every receipt of a PO line since `review.lead_time_since`, with its PO, vendor, value, and how far its PO line is billed, of every project or of one (`project`). The totals are over the project's or the whole read's, as Stock's are. |
| [review](functions/review.md) | The state of PR and PO data in IM4, as counts, for review; no value here is estimated. |
| [stock](functions/stock.md) | View GET yang merender halaman stok gudang (`warehouse/stock.html`) dari snapshot ERP tersimpan beserta filter proyek dan total stok. |
| [transfer_text](functions/transfer_text.md) | The transfers as tab-separated lines, ready to paste into a spreadsheet or a message. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [check_table_spec](attributes/check_table_spec.md) | Deklarasi `TableSpec` untuk tabel pemeriksaan kebutuhan material proyek sebelum pengajuan PR. |
| [CLASS_SOURCES](attributes/CLASS_SOURCES.md) | Daftar pasangan nilai dan label status klasifikasi work group untuk filter pada halaman kelas. |
| [classes_table_spec](attributes/classes_table_spec.md) | Deklarasi `TableSpec` untuk tabel klasifikasi nama work group pada halaman konfirmasi kelas. |
| [HISTORY_START](attributes/HISTORY_START.md) | Tanggal awal pembacaan riwayat lengkap pergerakan stok untuk satu holding (`2000-01-01`). |
| [lead_table_spec](attributes/lead_table_spec.md) | Deklarasi `TableSpec` untuk tabel rincian material pembentuk statistik lead time pada halaman Review. |
| [logger](attributes/logger.md) | Instance logger modul `warehouse.views`. |
| [MOVES_DAYS](attributes/MOVES_DAYS.md) | Jumlah hari ke belakang (`365`) pembacaan pergerakan stok saat halaman Moves tidak dipersempit ke satu holding. |
| [moves_table_spec](attributes/moves_table_spec.md) | Deklarasi `TableSpec` untuk tabel daftar pergerakan stok gudang. |
| [pasted_table_spec](attributes/pasted_table_spec.md) | Deklarasi `TableSpec` tanpa filter dan paginasi per halaman (batas 1000 baris) untuk daftar kode material tempelan via POST. |
| [PLAN_LABELS](attributes/PLAN_LABELS.md) | Pemetaan kunci ringkasan rencana kebutuhan proyek (`stock.ProjectPlan`) ke label teks pada kotak ringkasan. |
| [pr_po_table_spec](attributes/pr_po_table_spec.md) | Deklarasi `TableSpec` untuk tabel baris PR dan tautannya ke PO pada tab Review. |
| [receipts_table_spec](attributes/receipts_table_spec.md) | Deklarasi `TableSpec` untuk tabel penerimaan barang (GR) atas baris PO. |
| [stock_table_spec](attributes/stock_table_spec.md) | Deklarasi `TableSpec` untuk tabel daftar stok material di gudang. |
| [transaction_table_spec](attributes/transaction_table_spec.md) | Deklarasi `TableSpec` untuk tabel transaksi anomali pengadaan pada halaman Review. |
| [vendor_lead_table_spec](attributes/vendor_lead_table_spec.md) | Deklarasi `TableSpec` untuk tabel ringkasan waktu kirim per vendor pada halaman Review. |
