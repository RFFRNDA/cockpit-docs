# Attributes (account_payable.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ALLOCATION_DAYS](ALLOCATION_DAYS.md) | - | Jumlah maksimum hari alokasi kas (`10`) yang ditampilkan sekaligus oleh dropdown pencarian pada kartu proposal. |
| [answer_deadline_table_spec](answer_deadline_table_spec.md) | - | Spesifikasi `TableSpec` untuk tabel daftar jawaban approval matrix yang masih jatuh tempo pada halaman daftar proposal. |
| [attention_table_spec](attention_table_spec.md) | - | Spesifikasi `TableSpec` untuk tabel daftar item perhatian Treasury pada halaman Needs attention. |
| [BALANCE_REFRESH](BALANCE_REFRESH.md) | - | Selektor CSS region DOM pada halaman proposal yang diperbarui di tempat saat alokasi saldo kas dipilih atau dilepas. |
| [BATCH_LINES_PER_PAGE](BATCH_LINES_PER_PAGE.md) | - | Jumlah baris proposal per halaman (`10`) pada tabel daftar baris draft maupun proposal tercatat. |
| [BATCH_ROWS_PER_PAGE](BATCH_ROWS_PER_PAGE.md) | - | Jumlah AP per halaman (`10`) pada tabel dialog penambahan AP ke proposal pembayaran. |
| [BATCH_STATUSES](BATCH_STATUSES.md) | - | Tuple pilihan `(kode status, label)` dari `PaymentBatch.STATUS_LABELS` untuk filter status daftar proposal. |
| [DECISION_REFRESH](DECISION_REFRESH.md) | - | Selektor CSS region DOM halaman proposal yang diperbarui saat aksi keputusan massal atau salin kolom dijalankan. |
| [DEFAULT_STATUS_PICK](DEFAULT_STATUS_PICK.md) | - | Kunci pilihan awal (`'not_paid'`) pada kontrol filter `StatusScope`. |
| [DEFAULT_VIEW](DEFAULT_VIEW.md) | - | Nilai parameter query `view` (`'default'`) untuk mode tampilan ringkas pada halaman detail proposal. |
| [DISPUTED](DISPUTED.md) | - | Nilai parameter filter `show` (`'disputed'`) untuk menyaring baris proposal yang memiliki perbedaan keputusan antar penilai. |
| [DRAFT_REFRESH](DRAFT_REFRESH.md) | - | Selektor CSS region DOM halaman draft proposal yang diperbarui di tempat saat baris dihapus dari draft. |
| [DRAFT_SEARCH_ABOVE](DRAFT_SEARCH_ABOVE.md) | - | Ambang jumlah draft terbuka (`10`) sebelum tabel pemilih draft menampilkan kotak pencarian. |
| [ENTRIES_PER_PAGE](ENTRIES_PER_PAGE.md) | - | Jumlah baris `APEntry` per halaman (`25`) pada daftar AP utama dan tabel register instrumen. |
| [ERP_PAYMENTS_PAGE_SIZE](ERP_PAYMENTS_PAGE_SIZE.md) | - | Jumlah baris `ErpPayment` per halaman (`25`) pada tabel pembayaran di detail dan modal AP. |
| [ERP_PAYMENTS_TABLE_ID](ERP_PAYMENTS_TABLE_ID.md) | - | ID elemen HTML (`'ap-erp-payments-table'`) untuk tabel paginasi pembayaran ERP milik satu AP. |
| [FIGURES](FIGURES.md) | - | Instance `ListFigures` yang menyimpan cache urutan peringkat dan ringkasan angka daftar AP utama. |
| [import_history_table_spec](import_history_table_spec.md) | - | Spesifikasi `TableSpec` untuk tabel riwayat impor daftar nomor pembayaran. |
| [IMPORTS_PER_PAGE](IMPORTS_PER_PAGE.md) | - | Jumlah baris riwayat impor nomor pembayaran yang ditampilkan per halaman (`20`). |
| [IN_PLACE_ACTIONS](IN_PLACE_ACTIONS.md) | - | Tuple nama aksi POST proposal yang disimpan dan dirender ulang di tempat tanpa reload halaman penuh. |
| [LINE_REFRESH](LINE_REFRESH.md) | - | Selektor CSS region DOM halaman proposal yang dimuat ulang ketika satu baris keputusan matrix diubah. |
| [LINE_STATES](LINE_STATES.md) | - | Tuple nilai status jawaban baris pada approval matrix (`undecided`, `approved`, `rejected`) untuk filter `show`. |
| [LINES_SWAP](LINES_SWAP.md) | - | Daftar selektor CSS elemen (`hx-select-oob`) yang ikut diperbarui saat berpindah halaman pada tabel baris draft. |
| [LINK_CHOICES](LINK_CHOICES.md) | - | Jumlah maksimum pilihan installment bebas terdekat nominalnya (`20`) pada dropdown penautan pembayaran ERP. |
| [logger](logger.md) | - | Instance logger modul `account_payable.views` untuk mencatat kegagalan pra-pemanasan cache daftar AP. |
| [MATRIX_CHUNK](MATRIX_CHUNK.md) | - | Jumlah baris yang dimuat per potongan scroll (`100`) pada tabel approval matrix proposal. |
| [MAX_RESUMES](MAX_RESUMES.md) | - | Batas maksimum pengiriman ulang otomatis (`2`) pada halaman impor nomor pembayaran setelah sync ERP selesai. |
| [NO_ANOMALY_PICKED](NO_ANOMALY_PICKED.md) | - | Pesan error validasi ketika aksi penutupan anomali vendor dikirim tanpa memilih satu pun anomali. |
| [NO_FINDING](NO_FINDING.md) | - | Pesan error validasi ketika aksi pencatatan anomali vendor dikirim dengan deskripsi temuan kosong. |
| [NO_PAYMENT_METHOD](NO_PAYMENT_METHOD.md) | - | Template pesan penolakan saat AP LC atau SKBDN yang akan masuk proposal belum dipilih metode pembayarannya. |
| [NOTHING_TICKED](NOTHING_TICKED.md) | - | Pesan penolakan saat dialog tambah ke proposal dikirim tanpa satu pun installment yang dicentang. |
| [NOTHING_TO_SPLIT](NOTHING_TO_SPLIT.md) | - | Template pesan penolakan saat AP dalam pilihan dialog tidak memiliki sisa nominal yang dapat dipecah menjadi installment. |
| [PAID_TO_VENDOR](PAID_TO_VENDOR.md) | - | Konfigurasi `Column` beragregasi `ColumnSum` untuk menjumlahkan total pembayaran ERP kepada vendor per mata uang dan ekuivalen rupiahnya. |
| [PANEL_CHUNK](PANEL_CHUNK.md) | - | Jumlah baris installment (`50`) yang ditampilkan di panel modal AP sebelum kontrol muat lebih banyak muncul. |
| [PANEL_ROWS_FIELD](PANEL_ROWS_FIELD.md) | - | Nama field POST (`'rows'`) tempat panel installment mengirimkan seluruh baris editan dalam format JSON. |
| [PANEL_STATUSES](PANEL_STATUSES.md) | - | Tuple pasangan `(kode standing, label)` status installment yang dipakai filter dan teks pencarian panel AP. |
| [PAYMENT_SEARCH_FIELDS](PAYMENT_SEARCH_FIELDS.md) | - | Tuple field `ErpPayment` (`'number_payment'`, `'voucher_no'`) yang dicari oleh kotak pencarian tabel pembayaran dan panel installment. |
| [PLACE_NUMBERS](PLACE_NUMBERS.md) | - | Jumlah maksimum nomor pembayaran sampel (`5`) yang ditampilkan per kolom hasil pada ringkasan satu proses impor. |
| [PROPOSALS_PER_PAGE](PROPOSALS_PER_PAGE.md) | - | Jumlah baris proposal per halaman (`10`) pada tabel daftar proposal pembayaran. |
| [SCF_ALL](SCF_ALL.md) | - | Konstanta nilai pilihan default (`'everyone'`) pada kontrol cakupan `ScfScope`. |
| [SCF_PICKS](SCF_PICKS.md) | - | Pemetaan nilai pilihan `ScfScope` (`everyone`, `scf`, `non_scf`) ke label tampilannya. |
| [SEEN_IN_PLACE_ACTIONS](SEEN_IN_PLACE_ACTIONS.md) | - | Tuple aksi in-place (`decide`, `review_decide`, `remove_line`) yang efeknya langsung terlihat di baris sehingga tidak menampilkan toast. |
| [STALE_TICK](STALE_TICK.md) | - | Template pesan penolakan saat installment yang dicentang di dialog tambah proposal sudah tidak bebas lagi saat disimpan. |
| [STATUS_PICKS](STATUS_PICKS.md) | - | Pemetaan kunci pilihan `StatusScope` ke label tampilan dan daftar `payment_status` AP yang dicakupnya. |
| [SUBMIT_ACTIONS](SUBMIT_ACTIONS.md) | - | Tuple aksi perubahan fase pengajuan proposal (`start_review`, `return_to_draft`, `submit`) yang mensyaratkan izin `rbac.SUBMIT`. |
| [SUGGESTION_LIMIT](SUGGESTION_LIMIT.md) | - | Jumlah maksimum saran nama vendor atau kode proyek (`20`) yang dikembalikan oleh `ap_add_suggest`. |
| [UNKNOWN_ACTION](UNKNOWN_ACTION.md) | - | Pesan `ValidationError` ketika permintaan POST mengirim nama `action` yang tidak dikenali. |
| [VENDOR_APS_PER_PAGE](VENDOR_APS_PER_PAGE.md) | - | Jumlah baris AP per halaman (`25`) pada tab daftar AP di halaman detail vendor. |
| [VENDOR_INVOICES_SHOWN](VENDOR_INVOICES_SHOWN.md) | - | Batas jumlah faktur per kategori status (`30`) yang dimuat pada panel rincian faktur vendor di baris matrix proposal. |
| [VENDOR_REVIEWS_PER_PAGE](VENDOR_REVIEWS_PER_PAGE.md) | - | Jumlah baris riwayat verifikasi vendor per halaman (`10`) pada tab anomali di halaman detail vendor. |
| [VENDORS_PER_PAGE](VENDORS_PER_PAGE.md) | - | Jumlah baris vendor per halaman (`50`) pada tabel daftar verifikasi vendor. |
| [VOUCHER_VIEW](VOUCHER_VIEW.md) | - | Nilai parameter query `view` (`'voucher'`) untuk menampilkan teks voucher dan Check No secara utuh. |
