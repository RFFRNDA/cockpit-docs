# Functions (custom_auth.views)

| Function | Description |
| :--- | :--- |
| [user_create](user_create.md) | View terautentikasi untuk membuat akun CustomUser baru beserta validasi nomor WhatsApp dan penetapan role terpilih lalu mengarahkan ke halaman edit pengguna. |
| [user_delete](user_delete.md) | View terautentikasi untuk mengonfirmasi dan menghapus CustomUser dengan penjagaan terhadap penghapusan akun sendiri, AccessLockout, dan relasi terproteksi. |
| [user_list](user_list.md) | View terautentikasi untuk menampilkan daftar CustomUser dengan pencarian teks q serta filter berdasarkan Role. |
| [user_two_factor_reset](user_two_factor_reset.md) | Remove a person's authenticator apps and recovery codes; they sign in with the password alone until they register another. |
| [user_update](user_update.md) | View terautentikasi untuk menyunting profil, password, dan role CustomUser dengan proteksi AccessLockout serta menampilkan panel ringkasan akses bila berwenang. |
