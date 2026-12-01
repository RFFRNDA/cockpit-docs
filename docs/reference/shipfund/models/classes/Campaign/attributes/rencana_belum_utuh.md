# rencana_belum_utuh

Kalimat yang menyebut apa yang menahan rencana ini dikirim ke review.

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Campaign`

## Remarks

Kosong berarti tidak ada yang menahannya.

Aturan-aturan di bawah baru punya arti kalau seluruh daftar tahapnya
dibaca sekaligus, jadi tempatnya di gerbang ini dan bukan di form tiap
tahap. Ditegakkan per penyuntingan, dua di antaranya mengunci: rencana
yang bobotnya baru 40% bukan kesalahan melainkan rencana yang baru
separuh diketik, dan urutan tanggal yang dijaga per baris menolak setiap
langkah yang bisa membetulkannya -- menyunting tanggalnya ditolak karena
tetangganya jadi mendahului, dan menukar nomornya lebih dulu ditolak
karena sesudah tukar tanggalnya yang terbalik.

Semua kalimat dipulangkan sekaligus, bukan yang pertama saja. Rencana
yang dikembalikan tiga kali berturut-turut untuk tiga hal berbeda
membuat orangnya mengirim ulang untuk mencari tahu apa lagi, bukan
membetulkan sekali jalan.
