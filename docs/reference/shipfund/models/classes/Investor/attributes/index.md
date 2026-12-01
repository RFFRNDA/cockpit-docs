# Attributes (Investor)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bank_tujuan](bank_tujuan.md) | - | Relasi ForeignKey opsional ke Bank tujuan pengiriman imbal hasil dan pengembalian pokok investor. |
| [bisa_dibayar](bisa_dibayar.md) | - | Punya alamat pulang untuk imbal hasil dan pokoknya? |
| [boleh_menempatkan](boleh_menempatkan.md) | - | Properti yang bernilai True hanya jika status KYC investor sudah TERVERIFIKASI. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pembuatan profil investor secara otomatis. |
| [has_kyc_document](has_kyc_document.md) | - | Did this investor upload anything an administrator can verify? |
| [kyc](kyc.md) | - | Status verifikasi KYC investor sesuai pilihan pada KYC_CHOICES. |
| [KYC_CHOICES](KYC_CHOICES.md) | - | Daftar pilihan status verifikasi KYC investor yaitu BELUM, PROSES, dan TERVERIFIKASI. |
| [KYC_NEEDS_DOCUMENT](KYC_NEEDS_DOCUMENT.md) | - | Pesan galat validasi ketika status KYC hendak ditetapkan TERVERIFIKASI tanpa dokumen identitas terunggah. |
| [nama](nama.md) | - | Nama lengkap atau nama entitas profil investor. |
| [nama_pemilik_rekening](nama_pemilik_rekening.md) | - | Nama pemilik rekening tujuan yang harus sesuai dengan nama pada dokumen KYC. |
| [rekening_tujuan](rekening_tujuan.md) | - | Nomor rekening bank tujuan pengiriman imbal hasil dan pokok milik investor. |
| [tipe](tipe.md) | - | Jenis investor (ritel atau institusi) sesuai pilihan pada TIPE_CHOICES. |
| [TIPE_CHOICES](TIPE_CHOICES.md) | - | Daftar pilihan tipe pemodal yaitu RITEL dan INSTITUSI. |
| [user](user.md) | - | Relasi OneToOneField ke akun pengguna pemilik profil pendanaan investor. |
