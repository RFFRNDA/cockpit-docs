# Methods (DisbursementCreateView)

| Method | Description |
| :--- | :--- |
| [dispatch](dispatch.md) | Memuat Milestone terkait beserta campaign dan surveyor pemverifikasinya sebelum menjalankan alur CreateView. |
| [form_valid](form_valid.md) | Memeriksa can_request_disbursement pada milestone, mengaitkan milestone ke instance Disbursement, menyimpan pengajuan, dan mengirim notifikasi. |
| [get](get.md) | Mengarahkan keluar lewat _sudah_diajukan bila pengajuan pencairan milestone sudah ada, atau menampilkan formulir pengajuan baru. |
| [get_context_data](get_context_data.md) | Menambahkan objek milestone dan campaign ke konteks template formulir pencairan. |
| [get_form_kwargs](get_form_kwargs.md) | Menyisipkan objek campaign dari milestone ke argumen DisbursementForm agar validasi nominal memeriksa dana tersedia escrow. |
| [get_success_url](get_success_url.md) | Mengembalikan URL halaman Issuer Desk sebagai tujuan redirect setelah pengajuan pencairan berhasil disimpan. |
| [post](post.md) | Mengarahkan keluar lewat _sudah_diajukan bila pencairan sudah pernah dibuat, atau memproses pengiriman form pengajuan pencairan. |
