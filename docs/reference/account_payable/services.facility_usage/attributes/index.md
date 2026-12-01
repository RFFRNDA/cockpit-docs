# Attributes (account_payable.services.facility_usage)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [NO_AMOUNT](NO_AMOUNT.md) | - | Kode alasan (`'no_amount'`) ketika seluruh item `Use` penahan limit tidak mencantumkan nominal. |
| [NO_LISTS](NO_LISTS.md) | - | Kode alasan (`'no_lists'`) ketika belum ada daftar bank pada atau sebelum tanggal acuan untuk fasilitas terkait. |
| [NO_RULE](NO_RULE.md) | - | Kode alasan (`'no_rule'`) ketika baris limit fasilitas tidak memiliki aturan pemulihan (`restoration`) yang dikenali. |
| [RESTORATION](RESTORATION.md) | - | Pemetaan nilai `finance.Restoration` ke fungsi yang menyaring daftar `Use` yang masih membebani limit fasilitas. |
| [WHY](WHY.md) | - | Pemetaan kode alasan tidak terhitungnya penggunaan limit ke kalimat penjelasan bagi pembaca. |
| [ZERO](ZERO.md) | - | Konstanta `Decimal('0')` yang digunakan sebagai titik awal penjumlahan pemakaian fasilitas. |
