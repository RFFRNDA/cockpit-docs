# Attributes (VendorPriceHistory)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Timestamp waktu pencatatan baris riwayat harga vendor. |
| [currency](currency.md) | - | Kode mata uang tiga huruf untuk harga satuan historis ini. |
| [effective_date](effective_date.md) | - | Tanggal mulai berlakunya harga satuan pada baris riwayat. |
| [matrix](matrix.md) | - | Relasi ForeignKey ke `VendorCandidateMatrix` pemilik riwayat harga ini. |
| [unit_price](unit_price.md) | - | Nilai harga satuan pada tanggal efektif tertentu dengan batas minimal 0. |
