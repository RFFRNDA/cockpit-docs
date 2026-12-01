# inbox.views

Halaman kotak masuk dan potongan untuk lonceng. Tiap orang hanya menyentuh barisnya sendiri.

## Definition

- **Type:** Module
- **Module:** Inbox
- **Namespace:** `inbox.views`

## Remarks

Rutenya dipasang tanpa `app_name`, jadi `AppAccessMiddleware` tidak
mencocokkannya ke modul sebuah role: kotak masuk milik semua yang login, bukan
satu modul yang dibuka lewat peran. Yang menjaganya `masuk` (potongan dan
aksi) dan `masuk_halaman` (halaman kotak masuk sendiri) di sini, dan
penyaringan `penerima=request.user` di setiap query.

Permintaan dari lonceng (`X-Requested-With: XMLHttpRequest`) dan dari tabel
(`HX-Request`) tidak pernah dijawab halaman login: sesi yang berakhir dijawab 401
tanpa badan, karena redirect yang diikuti `fetch` atau htmx sampai ke pemanggilnya
sebagai 200 berisi halaman login (md_files/design/07-pemuatan-lazy.md §7.1).

## Functions

| Function | Description |
| :--- | :--- |
| [baris](functions/baris.md) | Region tabelnya saja, diambil lewat htmx saat nomor halaman diklik. |
| [buka](functions/buka.md) | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya (skrip: kembalikan jumlahnya). |
| [daftar](functions/daftar.md) | View berautentikasi untuk merender halaman utama daftar Inbox beserta tabel notifikasi pengguna dan jumlah belum dibaca. |
| [jumlah](functions/jumlah.md) | Hanya jumlah belum dibaca, untuk lonceng yang menyegarkan badge-nya. |
| [panel](functions/panel.md) | N pemberitahuan terbaru sebagai potongan HTML, diminta lonceng saat panelnya dibuka. |
| [preferences](functions/preferences.md) | The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp. |
| [tabel_spec](functions/tabel_spec.md) | Deklarasi tabel kotak masuk milik `user`. |
| [tandai_semua](functions/tandai_semua.md) | View POST untuk menandai seluruh notifikasi belum dibaca milik pengguna saat ini sebagai terbaca lalu mengembalikan JSON unread nol untuk skrip atau redirect. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BARIS_PER_HALAMAN](attributes/BARIS_PER_HALAMAN.md) | Jumlah baris per halaman pada tabel Inbox yang ditetapkan sebesar 25. |
| [masuk](attributes/masuk.md) | Decorator autentikasi untuk endpoint potongan dan aksi yang mengarahkan permintaan navigasi anonim ke login menuju daftar Inbox atau menjawab 401 untuk skrip. |
| [masuk_halaman](attributes/masuk_halaman.md) | Decorator autentikasi untuk halaman penuh yang mengarahkan permintaan navigasi anonim ke login dengan URL lengkap tujuan saat ini. |
| [PANEL_BAWAAN](attributes/PANEL_BAWAAN.md) | Jumlah default notifikasi terbaru yang dimuat pada panel lonceng yaitu 8 baris. |
| [PANEL_MAKS](attributes/PANEL_MAKS.md) | Batas atas jumlah notifikasi terbaru yang dapat diminta oleh endpoint panel lonceng yaitu 20 baris. |
