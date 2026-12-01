# Attributes (warehouse.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [check_table_spec](check_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel pemeriksaan kebutuhan material proyek sebelum pengajuan PR. |
| [CLASS_SOURCES](CLASS_SOURCES.md) | - | Daftar pasangan nilai dan label status klasifikasi work group untuk filter pada halaman kelas. |
| [classes_table_spec](classes_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel klasifikasi nama work group pada halaman konfirmasi kelas. |
| [HISTORY_START](HISTORY_START.md) | - | Tanggal awal pembacaan riwayat lengkap pergerakan stok untuk satu holding (`2000-01-01`). |
| [lead_table_spec](lead_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel rincian material pembentuk statistik lead time pada halaman Review. |
| [logger](logger.md) | - | Instance logger modul `warehouse.views`. |
| [MOVES_DAYS](MOVES_DAYS.md) | - | Jumlah hari ke belakang (`365`) pembacaan pergerakan stok saat halaman Moves tidak dipersempit ke satu holding. |
| [moves_table_spec](moves_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel daftar pergerakan stok gudang. |
| [pasted_table_spec](pasted_table_spec.md) | - | Deklarasi `TableSpec` tanpa filter dan paginasi per halaman (batas 1000 baris) untuk daftar kode material tempelan via POST. |
| [PLAN_LABELS](PLAN_LABELS.md) | - | Pemetaan kunci ringkasan rencana kebutuhan proyek (`stock.ProjectPlan`) ke label teks pada kotak ringkasan. |
| [pr_po_table_spec](pr_po_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel baris PR dan tautannya ke PO pada tab Review. |
| [receipts_table_spec](receipts_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel penerimaan barang (GR) atas baris PO. |
| [stock_table_spec](stock_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel daftar stok material di gudang. |
| [transaction_table_spec](transaction_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel transaksi anomali pengadaan pada halaman Review. |
| [vendor_lead_table_spec](vendor_lead_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel ringkasan waktu kirim per vendor pada halaman Review. |
