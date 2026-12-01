# Attributes (LeadTime)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [lead_class](lead_class.md) | - | Kode kelas lead time unik yang merujuk pilihan pada `LeadClass`. |
| [max_days](max_days.md) | - | Jumlah hari lead time maksimum di antara work group yang tiba pada kelas ini. |
| [median_days](median_days.md) | - | Nilai median hari dari PO hingga kedatangan di galangan untuk kelas lead time ini. |
| [min_days](min_days.md) | - | Jumlah hari lead time minimum di antara work group yang tiba pada kelas ini. |
| [objects](objects.md) | - | Manager model yang menggunakan `GuardedQuerySet` untuk kueri `LeadTime`. |
| [population](population.md) | - | Jumlah total work group dalam kelas ini, baik yang sudah tiba maupun belum. |
| [sample_size](sample_size.md) | - | Jumlah work group yang memiliki data tanggal lengkap untuk menghitung median. |
| [synced_at](synced_at.md) | - | Waktu pembaruan terakhir catatan `LeadTime` oleh proses ETL. |
