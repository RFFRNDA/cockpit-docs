# custom_auth.views

View CRUD manajemen pengguna (user_list, user_create, user_update, user_delete) dan reset authenticator two-factor pengguna.

## Definition

- **Type:** Module
- **Module:** Custom Auth
- **Namespace:** `custom_auth.views`

## Functions

| Function | Description |
| :--- | :--- |
| [user_create](functions/user_create.md) | View terautentikasi untuk membuat akun CustomUser baru beserta validasi nomor WhatsApp dan penetapan role terpilih lalu mengarahkan ke halaman edit pengguna. |
| [user_delete](functions/user_delete.md) | View terautentikasi untuk mengonfirmasi dan menghapus CustomUser dengan penjagaan terhadap penghapusan akun sendiri, AccessLockout, dan relasi terproteksi. |
| [user_list](functions/user_list.md) | View terautentikasi untuk menampilkan daftar CustomUser dengan pencarian teks q serta filter berdasarkan Role. |
| [user_two_factor_reset](functions/user_two_factor_reset.md) | Remove a person's authenticator apps and recovery codes; they sign in with the password alone until they register another. |
| [user_update](functions/user_update.md) | View terautentikasi untuk menyunting profil, password, dan role CustomUser dengan proteksi AccessLockout serta menampilkan panel ringkasan akses bila berwenang. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [WHATSAPP_ERROR](attributes/WHATSAPP_ERROR.md) | Pesan error terjemahan yang ditampilkan saat input nomor WhatsApp pada form pengguna tidak valid. |
