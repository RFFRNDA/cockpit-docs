# inbox.api

Pintu masuk untuk app yang ingin memberi kabar ke seseorang.

## Definition

- **Type:** Module
- **Module:** Inbox
- **Namespace:** `inbox.api`

## Remarks

Hanya fungsi Python; sengaja tidak ada endpoint HTTP untuk mengirim, jadi tidak
ada orang atau mesin di luar proses ini yang bisa menulis ke kotak masuk
orang lain.
`inbox` tidak mengimpor app pengirim. Daftar siapa yang menerima apa tetap milik
app pengirim (lihat `shipfund/notifications.py`); yang dikerjakan di sini hanya
mencatat dan membacakan, dan meneruskan kabar yang tercatat ke WhatsApp orangnya
bila ia punya nomor dan tidak mematikan jenis kabarnya (`kirim`).

Tiap pengiriman menyebut jenis kabarnya (`inbox.kinds`), yang dideklarasikan
pengirimnya. Kata-kata tiap kabar juga dideklarasikan pengirimnya
(`inbox.notices.Notice`), supaya admin bisa menggantinya, dan kabar yang diulang dikenali dari
notifikasinya, bukan dari judulnya.

## Functions

| Function | Description |
| :--- | :--- |
| [jumlah_belum_dibaca](functions/jumlah_belum_dibaca.md) | Jumlah pemberitahuan milik `user` yang belum dibaca, paling banyak `BADGE_BATAS + 1`. |
| [jumlah_untuk_halaman](functions/jumlah_untuk_halaman.md) | `jumlah_belum_dibaca` untuk user request ini, sekali per request. |
| [kirim](functions/kirim.md) | Catat satu pemberitahuan `notice` untuk `penerima`, sebuah user, dan kirim juga ke WhatsApp-nya bila ia mau. |
| [kirim_banyak](functions/kirim_banyak.md) | `kirim` untuk sekumpulan user sekaligus, dengan satu serah-terima ke WhatsApp untuk semuanya. |
| [kirim_banyak_sekali](functions/kirim_banyak_sekali.md) | `kirim_sekali` for many users, with one hand-over to WhatsApp for all: None is skipped, and a user named twice is told once. |
| [kirim_sejak](functions/kirim_sejak.md) | `kirim`, except None when `penerima` was already sent this `notice` for `url` at or after `sejak`, read or not. |
| [kirim_sekali](functions/kirim_sekali.md) | `kirim`, tapi tidak mengulang selama `penerima` masih punya kabar `notice` belum dibaca untuk `url` yang sama. |
| [sidik_kotak](functions/sidik_kotak.md) | Satu string yang berubah kapan pun isi kotak masuk `user` berubah. |
| [terbaru](functions/terbaru.md) | `batas` pemberitahuan terbaru milik `user`, hanya kolom yang dicetak panel. |
| [texted](functions/texted.md) | The people a text of `kind` can go to: active, with a WhatsApp number, and not switched off. |
| [tujuan_aman](functions/tujuan_aman.md) | True kalau `url` kosong atau path di situs ini. |
| [whatsapp_key](functions/whatsapp_key.md) | The key the gateway sends once per number by: the notice itself, so a repeated hand-over sends once. |
| [whatsapp_text](functions/whatsapp_text.md) | The text of the notice `row` for a phone: title, message, and the page link. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BADGE_BATAS](attributes/BADGE_BATAS.md) | Angka maksimum pada badge notifikasi belum dibaca sebelum tampilan memotongnya menjadi 99+. |
