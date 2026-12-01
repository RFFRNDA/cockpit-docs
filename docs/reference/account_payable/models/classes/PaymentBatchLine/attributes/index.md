# Attributes (PaymentBatchLine)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [added_by](added_by.md) | - | Relasi opsional ke pengguna yang menambahkan baris installment ke draft proposal. |
| [batch](batch.md) | - | Relasi foreign key ke `PaymentBatch` tempat baris ini diajukan. |
| [installment](installment.md) | - | Relasi foreign key ke `Installment` yang tercakup dalam baris proposal. |
| [objects](objects.md) | - | Manager bawaan `PaymentBatchLine` yang menggunakan `PaymentBatchLineQuerySet`. |
| [remark](remark.md) | - | Catatan keterangan pengusul pada satu baris proposal yang diisi saat draft. |
| [REMARK_LENGTH](REMARK_LENGTH.md) | - | Batas maksimum jumlah karakter (`500`) untuk catatan `remark` baris proposal. |
