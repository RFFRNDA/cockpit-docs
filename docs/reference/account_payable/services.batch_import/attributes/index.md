# Attributes (account_payable.services.batch_import)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ASKED_NOT_FOUND](ASKED_NOT_FOUND.md) | - | Pesan status ketika nomor pembayaran sudah ditanyakan ke ERP namun tetap tidak ditemukan di AP mana pun. |
| [COLUMN](COLUMN.md) | - | Nama header kolom wajib (`'Number Payment'`) untuk template impor daftar nomor pembayaran. |
| [HELD_GONE](HELD_GONE.md) | - | Pesan status ketika nomor pembayaran yang sempat ditahan sync saat impor sudah tidak berada dalam tahanan lagi. |
| [MAX_ROWS](MAX_ROWS.md) | - | Batas maksimum jumlah nomor pembayaran (`1000`) yang diterima dalam satu kali impor batch. |
| [MESSAGES](MESSAGES.md) | - | Pemetaan kode masalah impor nomor pembayaran ke pesan penjelas bagi Treasury. |
| [OUTCOME_LABELS](OUTCOME_LABELS.md) | - | Pemetaan kode hasil non-masalah pada `PaymentNumberImportRow` ke label statusnya. |
| [SEPARATORS](SEPARATORS.md) | - | Pola regex terkompilasi untuk memisahkan daftar nomor pembayaran berdasarkan koma atau tab. |
| [TEMPLATE_HEADER](TEMPLATE_HEADER.md) | - | Daftar header kolom (`['Number Payment']`) untuk berkas template Excel impor nomor pembayaran. |
