# Attributes (Document)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [berkas](berkas.md) | - | Berkas unggahan dokumen bukti yang divalidasi dengan validate_document. |
| [BOLEH_DISUNTING](BOLEH_DISUNTING.md) | - | Frozenset kategori dokumen ('BUKTI_MILESTONE') yang masih dapat disunting atau dihapus oleh pengunggahnya sebelum tahap diajukan. |
| [boleh_disunting](boleh_disunting_2.md) | - | Berkas ini masih boleh dibereskan atau dihapus pengunggahnya? |
| [campaign](campaign.md) | - | Relasi ForeignKey opsional ke Campaign induk untuk dokumen kategori PROYEK atau KEUANGAN. |
| [diunggah_oleh](diunggah_oleh.md) | - | Relasi ForeignKey opsional ke akun pengguna yang mengunggah dokumen. |
| [diunggah_pada](diunggah_pada.md) | - | Waktu pengunggahan dokumen yang dicatat otomatis. |
| [INDUK](INDUK.md) | - | Pemetaan setiap kategori dokumen ke nama field induk wajibnya yaitu campaign, milestone, atau investor. |
| [investor](investor.md) | - | Relasi ForeignKey opsional ke Investor induk untuk dokumen kategori KYC. |
| [judul](judul.md) | - | Judul berkas dokumen bukti. |
| [kategori](kategori.md) | - | Kategori berkas dokumen sesuai pilihan pada KATEGORI_CHOICES. |
| [KATEGORI_CHOICES](KATEGORI_CHOICES.md) | - | Daftar pilihan kategori berkas bukti yaitu PROYEK, BUKTI_MILESTONE, LAPORAN_SURVEYOR, KEUANGAN, dan KYC. |
| [milestone](milestone.md) | - | Relasi ForeignKey opsional ke Milestone induk untuk dokumen kategori BUKTI_MILESTONE atau LAPORAN_SURVEYOR. |
| [PENGUNGGAH](PENGUNGGAH.md) | - | Pemetaan setiap kategori dokumen ke scope kemampuan pengunggahnya, atau None khusus untuk dokumen KYC investor. |
| [TERLIHAT_INVESTOR](TERLIHAT_INVESTOR.md) | - | Frozenset kategori dokumen ('PROYEK', 'BUKTI_MILESTONE', 'LAPORAN_SURVEYOR') yang boleh ditampilkan kepada investor di halaman campaign. |
| [terlihat_investor](terlihat_investor_2.md) | - | Properti yang menandakan apakah kategori dokumen ini termasuk dalam TERLIHAT_INVESTOR. |
