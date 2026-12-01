# Attributes (account_payable.services.attention)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [DOCUMENT_TWICE_SETTLE](DOCUMENT_TWICE_SETTLE.md) | - | Template pesan tindakan ketika dua AP memegang dokumen LC/SKBDN yang sama dan sync tidak dapat menggabungkannya secara otomatis. |
| [HELD_APPROVAL_ACTION](HELD_APPROVAL_ACTION.md) | - | Pesan tindakan untuk persetujuan yang tertahan agar pembayaran pengganti di ERP ditautkan ke installment di halaman AP. |
| [HELD_APPROVAL_WHY](HELD_APPROVAL_WHY.md) | - | Pesan alasan untuk installment yang persetujuannya ditahan karena pembayarannya diambil kembali oleh ERP. |
| [HELD_NAMED](HELD_NAMED.md) | - | Batas jumlah pembayaran pembanding (`6`) yang ditampilkan namanya sebelum sisanya diringkas sebagai angka tambahan. |
| [HOLD_ACTIONS](HOLD_ACTIONS.md) | - | Pemetaan setiap alasan penahanan `HeldErpPayment.reason` ke teks tindakan yang perlu diambil oleh Treasury. |
| [HOLD_WHY](HOLD_WHY.md) | - | Pemetaan teks alasan khusus penahanan pembayaran (`HOLD_OVER_THE_BILL`) sesuai perhitungan sync. |
| [LEDGER_ACTION](LEDGER_ACTION.md) | - | Pesan tindakan untuk pembayaran non-payable di ledger yang masih tertahan oleh proposal, pembayaran manual, ikatan tangan, atau rencana termin. |
| [LEDGER_REASONS](LEDGER_REASONS.md) | - | Pemetaan setiap `kind` non-payable pada `ErpPayment` ke alasan mengapa pembayaran tidak dianggap tagihan vendor. |
| [LOOKALIKE_ACTION](LOOKALIKE_ACTION.md) | - | Pesan tindakan bagi pasangan vendor bernama mirip agar memilih satu nama jika keduanya adalah vendor yang sama. |
| [LOOKALIKE_WHY](LOOKALIKE_WHY.md) | - | Template pesan alasan yang mencantumkan nama serta jumlah AP milik kedua vendor yang namanya mirip. |
| [MISJOINED_ACTIONS](MISJOINED_ACTIONS.md) | - | Pemetaan status penahanan `ErpPayment.treasury_kept` ke pesan tindakan untuk memisahkan pembayaran tergabung yang berbeda jenis. |
| [MISJOINED_WHY](MISJOINED_WHY.md) | - | Pesan alasan untuk pembayaran yang berada di satu AP bersama pembayaran jenis lain (berpartner vs tanpa partner). |
| [OBLIGO_ACTIONS](OBLIGO_ACTIONS.md) | - | Pemetaan kode masalah pemeriksaan BTD Obligo (`MISSING`, `OTHER_VENDOR`) ke pesan tindakan perbaikannya. |
| [OBLIGO_GAPS_ACTION](OBLIGO_GAPS_ACTION.md) | - | Pesan tindakan standar agar pengguna melengkapi sel yang kosong pada baris di halaman Obligo. |
| [TAKEN_BACK_RECORD_ACTION](TAKEN_BACK_RECORD_ACTION.md) | - | Pesan tindakan bagi baris proposal tercatat yang pembayarannya ditarik kembali di ERP untuk diperiksa atau ditautkan ke pembayaran baru. |
| [TAKEN_BACK_RECORD_WHY](TAKEN_BACK_RECORD_WHY.md) | - | Pesan alasan bagi baris proposal tercatat yang pembayarannya telah diambil kembali oleh ERP sejak dicatat. |
| [USAGE_ACTIONS](USAGE_ACTIONS.md) | - | Pemetaan setiap kode temuan `facility_usage_check` ke instruksi tindakan perbaikan di AP, ERP, atau rekap bank. |
