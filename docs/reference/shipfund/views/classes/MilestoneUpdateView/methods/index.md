# Methods (MilestoneUpdateView)

| Method | Description |
| :--- | :--- |
| [form_invalid](form_invalid.md) | Isian di baris daftar memulangkan pesannya ke daftar itu. |
| [form_valid](form_valid.md) | Menyimpan pembaruan rencana atau bobot milestone lalu menampilkan pesan sukses sesuai mode penyuntingan. |
| [get](get.md) | Memeriksa status rencana melalui _tertutup sebelum menampilkan formulir penyuntingan milestone. |
| [get_context_data](get_context_data.md) | Menyertakan objek campaign dan view ke dalam konteks template penyuntingan milestone. |
| [get_form_class](get_form_class.md) | Memilih MilestoneBobotForm apabila hanya_bobot bernilai True, atau MilestoneForm untuk penyuntingan penuh. |
| [get_form_kwargs](get_form_kwargs.md) | Menyisipkan campaign terkait ke argumen form untuk validasi bobot dan urutan. |
| [get_success_url](get_success_url.md) | Mengembalikan URL detail campaign dengan akhiran JANGKAR_MILESTONE setelah penyimpanan berhasil. |
| [post](post.md) | Memeriksa batas penyuntingan melalui _tertutup sebelum memproses pembaruan milestone. |
