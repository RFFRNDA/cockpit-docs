# Attributes (ErpPartnerPaid)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Jumlah agregat pembayaran ERP posted kepada partner pada mata uang dan tanggal terkait. |
| [currency](currency.md) | - | Relasi foreign key ke `Currency` mata uang pembayaran. |
| [objects](objects.md) | - | Manager bawaan `ErpPartnerPaid` yang menggunakan `GuardedQuerySet`. |
| [paid_on](paid_on.md) | - | Tanggal `payment_date` ERP yang menjadi tanggal pencatatan dan konversi kurs IDR. |
| [partner](partner.md) | - | Relasi foreign key ke `ErpPartner` penerima pembayaran. |
| [payments](payments.md) | - | Banyaknya dokumen pembayaran ERP posted yang dijumlahkan pada baris agregat ini. |
