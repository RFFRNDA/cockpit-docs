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
| [dibaca_pada](attributes/dibaca_pada.md) | - |
| [dibuat_pada](attributes/dibuat_pada.md) | - |
| [judul](attributes/judul.md) | - |
| [penerima](attributes/penerima.md) | - |
| [pesan](attributes/pesan.md) | - |
| [repeat_key](attributes/repeat_key.md) | - |
| [sudah_dibaca](attributes/sudah_dibaca.md) | - |
| [url](attributes/url.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [tandai_dibaca](methods/tandai_dibaca.md) | Isi `dibaca_pada` kalau belum; yang sudah dibaca tidak digeser waktunya. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
