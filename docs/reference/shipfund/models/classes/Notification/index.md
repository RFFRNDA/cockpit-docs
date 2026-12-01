# Notification

Satu pemberitahuan untuk satu orang.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Notification
```

## Remarks

Hanya in-app; tidak ada email yang menyusul. Alasannya bukan kepraktisan
melainkan sebuah jawaban yang sudah diberikan ke laporan pentest, dan
penjelasan lengkapnya di `notifications.py` -- berkas yang sebaiknya dibaca
lebih dulu oleh siapa pun yang berniat menambahkan pengiriman email.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [dibaca](attributes/dibaca.md) | Penanda boolean apakah pemberitahuan sudah dibaca oleh penerima. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan notifikasi secara otomatis. |
| [judul](attributes/judul.md) | Judul ringkas pemberitahuan in-app. |
| [penerima](attributes/penerima.md) | Relasi ForeignKey ke akun pengguna penerima notifikasi. |
| [pesan](attributes/pesan.md) | Isi pesan teks detail pemberitahuan. |
| [repeat_key](attributes/repeat_key.md) | Identitas jenis notifikasi yang dipakai untuk mencegah duplikasi pengiriman pemberitahuan yang belum dibaca. |
| [url](attributes/url.md) | Tautan tujuan halaman yang dibuka saat notifikasi diklik. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
