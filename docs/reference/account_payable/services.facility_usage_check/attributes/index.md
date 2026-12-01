# Attributes (account_payable.services.facility_usage_check)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [CANDIDATES_NAMED](CANDIDATES_NAMED.md) | - | Batas jumlah nomor AP kandidat (`3`) yang dicantumkan eksplisit pada pesan `NUMBER_DIFFERS`. |
| [DEBITED_RUNNING](DEBITED_RUNNING.md) | - | Kode temuan (`'debited_running'`) saat rekap bank belum mencatat tahap UPAS lunas tetapi ERP sudah memegang pembayaran debit. |
| [EXPIRY_DIFFERS](EXPIRY_DIFFERS.md) | - | Kode temuan (`'expiry_differs'`) saat tanggal jatuh tempo dokumen di rekap bank berbeda dari tanggal kedaluwarsa AP. |
| [NO_AP](NO_AP.md) | - | Kode temuan (`'no_ap'`) saat tidak ditemukan AP bernomor dokumen sama maupun kandidat AP dari vendor dan proyek sama. |
| [NO_DEBIT](NO_DEBIT.md) | - | Kode temuan (`'no_debit'`) saat bank mencatat tahap UPAS sudah lunas tetapi ERP belum memiliki debit bernomor dokumen terkait. |
| [NOT_OPENED](NOT_OPENED.md) | - | Kode temuan (`'not_opened'`) saat dokumen tercatat di bank sudah terbit tetapi AP-nya belum ditandai dibuka. |
| [NUMBER_DIFFERS](NUMBER_DIFFERS.md) | - | Kode temuan (`'number_differs'`) saat nomor dokumen rekap tidak cocok dengan AP mana pun tetapi ada AP dengan vendor dan proyek yang sama. |
| [ONLY_FROM_ERP](ONLY_FROM_ERP.md) | - | Kode temuan (`'only_from_erp'`) saat AP bernomor sama hanya dibuat dari debit ERP dan belum diimpor oleh Treasury. |
| [OTHER_VENDOR_OR_PROJECT](OTHER_VENDOR_OR_PROJECT.md) | - | Kode temuan (`'other_vendor_or_project'`) saat AP bernomor sama memiliki vendor atau proyek berbeda dari rekap bank. |
| [RESULTS](RESULTS.md) | - | Tuple terurut delapan kode temuan pemeriksaan dokumen rekap penggunaan fasilitas. |
| [WHY](WHY.md) | - | Pemetaan setiap kode temuan pada `RESULTS` ke template kalimat penjelas untuk ditampilkan di halaman. |
