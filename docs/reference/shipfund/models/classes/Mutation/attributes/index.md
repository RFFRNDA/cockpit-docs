# Attributes (Mutation)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pencatatan baris mutasi ledger secara otomatis. |
| [INDUK](INDUK.md) | - | Pemetaan setiap jenis mutasi ke nama field induk wajibnya yaitu order, pencairan, jadwal, atau None untuk PENDANAAN. |
| [jadwal](jadwal.md) | - | Relasi ForeignKey opsional ke PaymentSchedule untuk mutasi jenis PEMBAYARAN. |
| [jenis](jenis.md) | - | Jenis transaksi mutasi ledger sesuai pilihan pada JENIS_CHOICES. |
| [JENIS_CHOICES](JENIS_CHOICES.md) | - | Daftar pilihan jenis mutasi ledger escrow meliputi SETORAN, PENDANAAN, PENCAIRAN, PEMBAYARAN, dan PENGEMBALIAN. |
| [keterangan](keterangan.md) | - | Keterangan ringkas mengenai sebab dan tujuan baris mutasi. |
| [MASUK](MASUK.md) | - | Frozenset jenis mutasi ('SETORAN', 'PENDANAAN') yang menambah saldo rekening escrow. |
| [menambah](menambah.md) | - | Properti yang mengembalikan True apabila jenis mutasi termasuk dalam himpunan MASUK. |
| [metode](metode.md) | - | Nama backend kustodian yang memproses mutasi ini sebagaimana tercatat dari EscrowBackend.NAMA. |
| [nominal](nominal.md) | - | Jumlah nominal rupiah pada baris mutasi ledger. |
| [order](order.md) | - | Relasi ForeignKey opsional ke Order untuk mutasi jenis SETORAN atau PENGEMBALIAN. |
| [pencairan](pencairan.md) | - | Relasi ForeignKey opsional ke Disbursement untuk mutasi jenis PENCAIRAN. |
| [referensi](referensi.md) | - | Nomor referensi unik dari kustodian per jenis setoran atau instruksi untuk pencocokan Webhook dan rekonsiliasi. |
| [rekening](rekening.md) | - | Relasi ForeignKey ke HoldingAccount tempat baris mutasi ledger dibukukan. |
| [status](status.md) | - | Status eksekusi baris mutasi di kustodian sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status mutasi escrow yaitu DIINSTRUKSIKAN, TEREKSEKUSI, dan DITOLAK. |
| [tanggal](tanggal.md) | - | Tanggal pembukuan instruksi atau eksekusi mutasi. |
