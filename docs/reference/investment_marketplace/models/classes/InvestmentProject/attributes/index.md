# Attributes (InvestmentProject)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [campaign_period](campaign_period.md) | - | Properti yang memformat rentang `start_date` dan `end_date` campaign menjadi string periode atau '-' jika keduanya kosong. |
| [component](component.md) | - | Properti yang mengambil objek komponen dari relasi `purchase_order` terkait atau `None` jika rantai relasi tidak tersedia. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan campaign secara otomatis. |
| [currency](currency.md) | - | Kode mata uang campaign berdasarkan `CURRENCY_CHOICES` dengan nilai bawaan 'USD'. |
| [CURRENCY_CHOICES](CURRENCY_CHOICES.md) | - | Daftar pilihan mata uang yang didukung pada campaign (`USD`, `IDR`, `EUR`). |
| [currency_symbol](currency_symbol.md) | - | Properti yang mengembalikan simbol mata uang ('Rp', '€', atau '$') sesuai nilai `currency`. |
| [description](description.md) | - | Deskripsi teks mengenai detail campaign pendanaan. |
| [end_date](end_date.md) | - | Tanggal berakhirnya periode penggalangan dana campaign yang bersifat opsional. |
| [FUNDED](FUNDED.md) | - | Konstanta string `'FUNDED'` untuk menandai stage pendanaan campaign yang telah mencapai target. |
| [FUNDED_LABEL](FUNDED_LABEL.md) | - | Label tampilan terjemahan untuk stage `'FUNDED'` yaitu `'Fully Funded'`. |
| [funding_received](funding_received.md) | - | Investments plus funding adjustments, rounds included. |
| [funding_stage](funding_stage.md) | - | `status`, except an ACTIVE campaign whose funding reaches the target reads FUNDED. |
| [funding_target](funding_target.md) | - | Target nominal dana yang ingin dihimpun campaign dengan nilai bawaan 0.00. |
| [goods_receipt_status](goods_receipt_status.md) | - | Properti yang menurunkan status penerimaan barang dari status kebutuhan pengadaan pada PO terkait. |
| [invoice_status](invoice_status.md) | - | Properti yang membaca status `Invoice` terkait dari modul `payment_gateway` berdasarkan proyek dan nomor PO, atau `'Not Invoiced'` jika tidak ditemukan. |
| [lead_time](lead_time.md) | - | Properti yang mengambil waktu tunggu pengiriman (`lead_time_days`) dari rute vendor terpilih atau penawaran awal vendor pada PO terkait. |
| [minimum_ticket](minimum_ticket.md) | - | Nominal investasi minimum yang diizinkan untuk satu transaksi pada campaign. |
| [objects](objects.md) | - | Manager default model `InvestmentProject` yang dibangun dari `InvestmentProjectQuerySet`. |
| [payment_status](payment_status.md) | - | Properti yang mengembalikan `'Disbursed / Paid'` bila ada package terkait berstatus `'DISBURSED'`, atau `'Pending Disbursement'` jika belum. |
| [po_amount](po_amount.md) | - | Properti yang mengembalikan total nilai PO terkait menggunakan fungsi `purchase_order_amount()`. |
| [progress_percentage](progress_percentage.md) | - | Properti yang menghitung persentase capaian `funding_received` terhadap `funding_target` dengan batas maksimum 100.0. |
| [project](project.md) | - | Relasi ForeignKey opsional ke `pinishi.models.Project` tempat campaign bernaung. |
| [project_name](project_name.md) | - | Properti yang mengembalikan nama proyek dari kebutuhan PO terkait, atau dari atribut `project` jika tersedia. |
| [purchase_order](purchase_order.md) | - | Relasi OneToOne opsional ke PO (`scm.PurchaseOrderIssue`) yang didanai oleh campaign ini. |
| [risk_level](risk_level.md) | - | Tingkat risiko campaign berdasarkan `RISK_LEVELS` dengan nilai bawaan 'MEDIUM'. |
| [RISK_LEVELS](RISK_LEVELS.md) | - | Daftar pilihan tingkat risiko campaign (`LOW`, `MEDIUM`, `HIGH`). |
| [roi_estimation](roi_estimation.md) | - | Estimasi persentase imbal hasil (ROI) campaign dalam desimal. |
| [shipment_status](shipment_status.md) | - | Properti yang menurunkan status pengiriman komponen dari status kebutuhan pengadaan pada PO terkait. |
| [start_date](start_date.md) | - | Tanggal dimulainya penggalangan dana campaign yang bersifat opsional. |
| [status](status.md) | - | Status alur kerja campaign yang dipilih berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'DRAFT'. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status alur kerja campaign (`DRAFT`, `ACTIVE`, `COMPLETED`, `CANCELLED`). |
| [target_arrival_date](target_arrival_date.md) | - | Properti yang mengambil tanggal target kedatangan komponen dari kebutuhan PO terkait atau `None` jika tidak tersedia. |
| [title](title.md) | - | Judul campaign pendanaan. |
| [updated_at](updated_at.md) | - | Timestamp waktu pembaruan terakhir data campaign secara otomatis. |
| [vendor](vendor.md) | - | Properti yang mengambil objek vendor dari penawaran pada `purchase_order` terkait atau `None` jika tidak tersedia. |
