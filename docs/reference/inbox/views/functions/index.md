# Functions (inbox.views)

| Function | Description |
| :--- | :--- |
| [baris](baris.md) | Region tabelnya saja, diambil lewat htmx saat nomor halaman diklik. |
| [buka](buka.md) | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya (skrip: kembalikan jumlahnya). |
| [daftar](daftar.md) | View berautentikasi untuk merender halaman utama daftar Inbox beserta tabel notifikasi pengguna dan jumlah belum dibaca. |
| [jumlah](jumlah.md) | Hanya jumlah belum dibaca, untuk lonceng yang menyegarkan badge-nya. |
| [panel](panel.md) | N pemberitahuan terbaru sebagai potongan HTML, diminta lonceng saat panelnya dibuka. |
| [preferences](preferences.md) | The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp. |
| [tabel_spec](tabel_spec.md) | Deklarasi tabel kotak masuk milik `user`. |
| [tandai_semua](tandai_semua.md) | View POST untuk menandai seluruh notifikasi belum dibaca milik pengguna saat ini sebagai terbaca lalu mengembalikan JSON unread nol untuk skrip atau redirect. |
