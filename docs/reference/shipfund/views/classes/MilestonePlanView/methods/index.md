# Methods (MilestonePlanView)

| Method | Description |
| :--- | :--- |
| [dispatch](dispatch.md) | Memuat objek Campaign target berdasarkan parameter pk sebelum memproses permintaan. |
| [form_valid](form_valid.md) | Mengaitkan milestone baru ke campaign terkait, menyimpannya, dan menampilkan pesan sukses. |
| [get](get.md) | Memeriksa izin perencana lewat refuse_unless_planner sebelum merender formulir penambahan milestone. |
| [get_context_data](get_context_data.md) | Menambahkan objek campaign dan view ke konteks template formulir milestone. |
| [get_form_kwargs](get_form_kwargs.md) | Menyisipkan objek campaign ke argumen MilestoneForm untuk validasi bobot dan urutan. |
| [get_initial](get_initial.md) | Mengisi nilai awal field urutan berdasarkan urutan milestone terakhir ditambah satu. |
| [get_success_url](get_success_url.md) | Mengembalikan URL detail campaign beserta JANGKAR_MILESTONE setelah milestone berhasil ditambahkan. |
| [post](post.md) | Memeriksa izin perencana lewat refuse_unless_planner sebelum memproses pengiriman formulir milestone. |
