# Methods (DisbursementUpdateView)

| Method | Description |
| :--- | :--- |
| [form_valid](form_valid.md) | Memeriksa boleh_mengeluarkan_dana pada campaign lalu memperbarui Disbursement ke status DIAJUKAN melalui query UPDATE bersyarat pada status BELUM_DISETUJUI. |
| [get](get.md) | Memeriksa keterbukaan penyuntingan lewat _tertutup sebelum menampilkan formulir penyuntingan pencairan. |
| [get_context_data](get_context_data.md) | Menambahkan objek milestone dan campaign milik pengajuan pencairan ke konteks template. |
| [get_form_kwargs](get_form_kwargs.md) | Menyisipkan campaign terkait ke argumen DisbursementForm untuk pengukuran sisa dana tersedia escrow. |
| [get_success_url](get_success_url.md) | Mengembalikan URL halaman Issuer Desk setelah perubahan pengajuan pencairan disimpan. |
| [post](post.md) | Memeriksa status lewat _tertutup sebelum memproses pembaruan pengajuan pencairan. |
