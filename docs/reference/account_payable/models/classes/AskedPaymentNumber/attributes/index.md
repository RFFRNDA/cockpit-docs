# Attributes (AskedPaymentNumber)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [asked_at](asked_at.md) | - | Timestamp terakhir kali nomor pembayaran ini diminta dari ERP oleh proses sync. |
| [NUMBER_LENGTH](NUMBER_LENGTH.md) | - | Panjang maksimum karakter nomor pembayaran yang diambil dari panjang field `ErpPayment.number_payment`. |
| [number_payment](number_payment.md) | - | Nomor pembayaran ERP unik yang telah dicari ke ERP selama jendela waktu `WINDOW`. |
| [WINDOW](WINDOW.md) | - | Durasi retensi penyimpanan nomor pembayaran (`1` jam) sebelum boleh ditanyakan kembali ke ERP. |
