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
| [daftar](functions/daftar.md) | - |
| [jumlah](functions/jumlah.md) | Hanya jumlah belum dibaca, untuk lonceng yang menyegarkan badge-nya. |
| [panel](functions/panel.md) | N pemberitahuan terbaru sebagai potongan HTML, diminta lonceng saat panelnya dibuka. |
| [preferences](functions/preferences.md) | The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp. |
| [tabel_spec](functions/tabel_spec.md) | Deklarasi tabel kotak masuk milik `user`. |
| [tandai_semua](functions/tandai_semua.md) | - |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BARIS_PER_HALAMAN](attributes/BARIS_PER_HALAMAN.md) | - |
| [masuk](attributes/masuk.md) | - |
| [masuk_halaman](attributes/masuk_halaman.md) | - |
| [PANEL_BAWAAN](attributes/PANEL_BAWAAN.md) | - |
| [PANEL_MAKS](attributes/PANEL_MAKS.md) | - |
