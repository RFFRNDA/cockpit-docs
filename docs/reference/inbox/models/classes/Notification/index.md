# Notification

Satu pemberitahuan untuk satu penerima.

## Definition

- **Type:** Class
- **Namespace:** `inbox.models`
- **Bases:** `models.Model`

```python
class Notification
```

## Remarks

"Sudah dibaca" adalah `dibaca_pada` yang terisi, bukan bool terpisah: satu
kolom menjawab "sudah?" dan "kapan?" sekaligus, dan tidak ada keadaan
setengah (bool True tanpa waktu). Jumlah yang belum dibaca dihitung dari
kolom itu, tidak disimpan.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [dibaca_pada](attributes/dibaca_pada.md) | Waktu saat notifikasi dibaca oleh penerima, atau bernilai null jika belum dibaca. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan notifikasi yang diisi otomatis saat baris pertama kali disimpan. |
| [judul](attributes/judul.md) | Judul notifikasi sepanjang maksimal 255 karakter. |
| [penerima](attributes/penerima.md) | Relasi ForeignKey ke user penerima notifikasi dengan penghapusan cascade. |
| [pesan](attributes/pesan.md) | Isi pesan notifikasi berupa teks panjang yang boleh dikosongkan. |
| [repeat_key](attributes/repeat_key.md) | Identitas pengirim notifikasi sepanjang maksimal 100 karakter untuk mengenali pengulangan kabar yang sama. |
| [sudah_dibaca](attributes/sudah_dibaca.md) | Properti boolean yang bernilai True apabila kolom dibaca_pada tidak null. |
| [url](attributes/url.md) | Path URL halaman tujuan saat notifikasi diklik sepanjang maksimal 255 karakter, atau kosong jika tidak bertautan. |

## Methods

| Method | Description |
| :--- | :--- |
| [tandai_dibaca](methods/tandai_dibaca.md) | Isi `dibaca_pada` kalau belum; yang sudah dibaca tidak digeser waktunya. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Mengatur pengurutan default berdasarkan dibuat_pada dan id menurun serta dua indeks komposit untuk query penerima dan waktu baca. |
