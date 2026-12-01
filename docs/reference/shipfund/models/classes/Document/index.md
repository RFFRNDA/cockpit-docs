# Document

Satu berkas bukti, digantung ke hal yang dibuktikannya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Document
```

## Remarks

Yang mencegah modul dokumen jadi satu keranjang berisi macam-macam berkas
bukan banyaknya pilihan kategori, melainkan **kategorinya menentukan ke mana
berkas itu menempel**. Bukti milestone yang digantung ke campaign kehilangan
satu-satunya hal yang membuatnya berarti: milestone mana yang ia buktikan.
Foto las lambung yang berdiri sendiri di daftar dokumen proyek tidak bisa
dipakai memverifikasi apa pun.

Karena itu tiap kategori menyebut satu induk wajib (`INDUK`), satu scope
yang mengizinkan mengunggahnya (`PENGUNGGAH`), dan apakah investor boleh
melihatnya (`TERLIHAT_INVESTOR`). Tiga kolom induk yang nullable di bawah
biasanya pertanda desain malas; di sini ia dijaga `clean()` yang menuntut
persis satu terisi dan induknya cocok dengan kategorinya, jadi baris yang
menggantung tanpa induk tidak bisa tersimpan.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [berkas](attributes/berkas.md) | - |
| [BOLEH_DISUNTING](attributes/BOLEH_DISUNTING.md) | - |
| [boleh_disunting](attributes/boleh_disunting_2.md) | Berkas ini masih boleh dibereskan atau dihapus pengunggahnya? |
| [campaign](attributes/campaign.md) | - |
| [diunggah_oleh](attributes/diunggah_oleh.md) | - |
| [diunggah_pada](attributes/diunggah_pada.md) | - |
| [INDUK](attributes/INDUK.md) | - |
| [investor](attributes/investor.md) | - |
| [judul](attributes/judul.md) | - |
| [kategori](attributes/kategori.md) | - |
| [KATEGORI_CHOICES](attributes/KATEGORI_CHOICES.md) | - |
| [milestone](attributes/milestone.md) | - |
| [PENGUNGGAH](attributes/PENGUNGGAH.md) | - |
| [TERLIHAT_INVESTOR](attributes/TERLIHAT_INVESTOR.md) | - |
| [terlihat_investor](attributes/terlihat_investor_2.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [may_be_read_by](methods/may_be_read_by.md) | Whether `user` may open this file through the media route. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
