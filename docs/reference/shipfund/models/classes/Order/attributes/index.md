# Attributes (Order)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bank_setor](bank_setor.md) | - | Relasi ForeignKey opsional ke Bank asal transfer investor untuk penempatan dana ini. |
| [belum_dibayar](belum_dibayar.md) | - | Properti yang menjumlahkan nominal seluruh baris PaymentSchedule pada order ini yang belum berstatus DIBAYAR. |
| [campaign](campaign.md) | - | Relasi ForeignKey ke Campaign tujuan penempatan dana. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pencatatan order penempatan dana secara otomatis. |
| [investor](investor.md) | - | Relasi ForeignKey ke Investor yang melakukan penempatan dana. |
| [lunas_penuh](lunas_penuh.md) | - | Tiap baris jadwal order ini sudah dibayar? |
| [masih_menunggu_setoran](masih_menunggu_setoran.md) | - | Setoran untuk order ini masih boleh dibukukan? |
| [menunggu_dana](menunggu_dana.md) | - | Properti yang bernilai True apabila order masih berstatus MENUNGGU_DANA. |
| [nominal](nominal.md) | - | Nominal dana dalam rupiah yang ditempatkan oleh investor. |
| [porsi_persen](porsi_persen.md) | - | Properti yang menghitung persentase porsi penempatan nominal terhadap target_dana campaign. |
| [status](status.md) | - | Status penempatan dana order sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status penempatan dana meliputi MENUNGGU_DANA, AKTIF, LUNAS, dan DIKEMBALIKAN. |
| [sudah_dibayar](sudah_dibayar.md) | - | Properti yang menjumlahkan nominal seluruh baris PaymentSchedule pada order ini yang sudah berstatus DIBAYAR. |
| [SUDAH_DISETOR](SUDAH_DISETOR.md) | - | Tuple status order ('AKTIF', 'LUNAS') yang menandakan dana transfer investor telah mendarat di escrow. |
| [tanggal](tanggal.md) | - | Tanggal dibuatnya penempatan dana order. |
| [va_number](va_number.md) | - | Nomor Virtual Account unik untuk order yang masih menunggu setoran sebagai pencocokan transfer di kustodian. |
