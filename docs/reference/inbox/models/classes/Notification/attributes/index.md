# Attributes (Notification)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [dibaca_pada](dibaca_pada.md) | - | Waktu saat notifikasi dibaca oleh penerima, atau bernilai null jika belum dibaca. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pembuatan notifikasi yang diisi otomatis saat baris pertama kali disimpan. |
| [judul](judul.md) | - | Judul notifikasi sepanjang maksimal 255 karakter. |
| [penerima](penerima.md) | - | Relasi ForeignKey ke user penerima notifikasi dengan penghapusan cascade. |
| [pesan](pesan.md) | - | Isi pesan notifikasi berupa teks panjang yang boleh dikosongkan. |
| [repeat_key](repeat_key.md) | - | Identitas pengirim notifikasi sepanjang maksimal 100 karakter untuk mengenali pengulangan kabar yang sama. |
| [sudah_dibaca](sudah_dibaca.md) | - | Properti boolean yang bernilai True apabila kolom dibaca_pada tidak null. |
| [url](url.md) | - | Path URL halaman tujuan saat notifikasi diklik sepanjang maksimal 255 karakter, atau kosong jika tidak bertautan. |
