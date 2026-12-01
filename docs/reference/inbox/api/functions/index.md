# Functions (inbox.api)

| Function | Description |
| :--- | :--- |
| [jumlah_belum_dibaca](jumlah_belum_dibaca.md) | Jumlah pemberitahuan milik `user` yang belum dibaca, paling banyak `BADGE_BATAS + 1`. |
| [jumlah_untuk_halaman](jumlah_untuk_halaman.md) | `jumlah_belum_dibaca` untuk user request ini, sekali per request. |
| [kirim](kirim.md) | Catat satu pemberitahuan `notice` untuk `penerima`, sebuah user, dan kirim juga ke WhatsApp-nya bila ia mau. |
| [kirim_banyak](kirim_banyak.md) | `kirim` untuk sekumpulan user sekaligus, dengan satu serah-terima ke WhatsApp untuk semuanya. |
| [kirim_banyak_sekali](kirim_banyak_sekali.md) | `kirim_sekali` for many users, with one hand-over to WhatsApp for all: None is skipped, and a user named twice is told once. |
| [kirim_sejak](kirim_sejak.md) | `kirim`, except None when `penerima` was already sent this `notice` for `url` at or after `sejak`, read or not. |
| [kirim_sekali](kirim_sekali.md) | `kirim`, tapi tidak mengulang selama `penerima` masih punya kabar `notice` belum dibaca untuk `url` yang sama. |
| [sidik_kotak](sidik_kotak.md) | Satu string yang berubah kapan pun isi kotak masuk `user` berubah. |
| [terbaru](terbaru.md) | `batas` pemberitahuan terbaru milik `user`, hanya kolom yang dicetak panel. |
| [texted](texted.md) | The people a text of `kind` can go to: active, with a WhatsApp number, and not switched off. |
| [tujuan_aman](tujuan_aman.md) | True kalau `url` kosong atau path di situs ini. |
| [whatsapp_key](whatsapp_key.md) | The key the gateway sends once per number by: the notice itself, so a repeated hand-over sends once. |
| [whatsapp_text](whatsapp_text.md) | The text of the notice `row` for a phone: title, message, and the page link. |
