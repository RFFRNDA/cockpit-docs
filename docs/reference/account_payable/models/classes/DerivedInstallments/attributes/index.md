# Attributes (DerivedInstallments)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created](created.md) | `int` | Jumlah `Installment` baru yang dibuat otomatis dari pembayaran ERP aktif. |
| [linked](linked.md) | `int` | Jumlah `ErpPayment` yang berhasil ditautkan ke `Installment` bebas bernominal sama. |
| [resized](resized.md) | `int` | Jumlah `Installment` cerminan pembayaran ERP yang ukurannya diubah mengikuti nominal baru pembayarannya. |
| [skipped](skipped.md) | `int` | Jumlah `ErpPayment` yang dilewati karena tidak ada ruang atau sudah dibuatkan cerminan sebelumnya. |
