# Attributes (PaymentSchedule)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [dibayar_pada](dibayar_pada.md) | - | Tanggal aktual baris jadwal dikonfirmasi dibayar oleh kustodian. |
| [indikasi](indikasi.md) | - | Penanda boolean apakah nominal pembayaran masih bersifat indikasi karena bergantung pada proyeksi laba skema bagi hasil. |
| [jatuh_tempo](jatuh_tempo.md) | - | Tanggal jatuh tempo pembayaran baris jadwal kepada investor. |
| [jenis](jenis.md) | - | Jenis pembayaran pada baris jadwal sesuai pilihan pada JENIS_CHOICES. |
| [JENIS_CHOICES](JENIS_CHOICES.md) | - | Daftar pilihan jenis pembayaran jadwal yaitu IMBAL dan POKOK. |
| [nominal](nominal.md) | - | Jumlah nominal rupiah yang dijadwalkan untuk dibayar pada baris ini. |
| [order](order.md) | - | Relasi ForeignKey ke Order pemilik baris jadwal pembayaran. |
| [status](status.md) | - | Status pemrosesan pembayaran baris jadwal sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pembayaran jadwal yaitu DIJADWALKAN, DIINSTRUKSIKAN, dan DIBAYAR. |
| [urutan](urutan.md) | - | Nomor urut baris pembayaran yang bersifat unik di dalam satu order. |
