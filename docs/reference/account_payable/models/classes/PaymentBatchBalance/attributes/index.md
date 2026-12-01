# Attributes (PaymentBatchBalance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [balance](balance.md) | - | Relasi foreign key ke `finance.OpeningBalance` yang disematkan ke proposal. |
| [batch](batch.md) | - | Relasi foreign key ke `PaymentBatch` yang bersandar pada saldo ini. |
| [idr](idr.md) | - | The balance in IDR at the pinned rate; None when the currency had no rate. |
| [objects](objects.md) | - | Manager kustom `PaymentBatchBalanceManager`. |
| [OWNER](OWNER.md) | - | Konstanta penanda tipe pemilik (`'batch'`) yang dipakai layar saldo kas untuk merujuk proposal pembayaran. |
| [rate](rate.md) | - | Nilai kurs IDR per unit mata uang saldo saat dipin (`1` untuk IDR, atau null jika kurs tidak ditemukan). |
