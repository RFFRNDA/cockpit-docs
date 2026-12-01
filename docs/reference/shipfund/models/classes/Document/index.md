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
| [berkas](attributes/berkas.md) | Berkas unggahan dokumen bukti yang divalidasi dengan validate_document. |
| [BOLEH_DISUNTING](attributes/BOLEH_DISUNTING.md) | Frozenset kategori dokumen ('BUKTI_MILESTONE') yang masih dapat disunting atau dihapus oleh pengunggahnya sebelum tahap diajukan. |
| [boleh_disunting](attributes/boleh_disunting_2.md) | Berkas ini masih boleh dibereskan atau dihapus pengunggahnya? |
| [campaign](attributes/campaign.md) | Relasi ForeignKey opsional ke Campaign induk untuk dokumen kategori PROYEK atau KEUANGAN. |
| [diunggah_oleh](attributes/diunggah_oleh.md) | Relasi ForeignKey opsional ke akun pengguna yang mengunggah dokumen. |
| [diunggah_pada](attributes/diunggah_pada.md) | Waktu pengunggahan dokumen yang dicatat otomatis. |
| [INDUK](attributes/INDUK.md) | Pemetaan setiap kategori dokumen ke nama field induk wajibnya yaitu campaign, milestone, atau investor. |
| [investor](attributes/investor.md) | Relasi ForeignKey opsional ke Investor induk untuk dokumen kategori KYC. |
| [judul](attributes/judul.md) | Judul berkas dokumen bukti. |
| [kategori](attributes/kategori.md) | Kategori berkas dokumen sesuai pilihan pada KATEGORI_CHOICES. |
| [KATEGORI_CHOICES](attributes/KATEGORI_CHOICES.md) | Daftar pilihan kategori berkas bukti yaitu PROYEK, BUKTI_MILESTONE, LAPORAN_SURVEYOR, KEUANGAN, dan KYC. |
| [milestone](attributes/milestone.md) | Relasi ForeignKey opsional ke Milestone induk untuk dokumen kategori BUKTI_MILESTONE atau LAPORAN_SURVEYOR. |
| [PENGUNGGAH](attributes/PENGUNGGAH.md) | Pemetaan setiap kategori dokumen ke scope kemampuan pengunggahnya, atau None khusus untuk dokumen KYC investor. |
| [TERLIHAT_INVESTOR](attributes/TERLIHAT_INVESTOR.md) | Frozenset kategori dokumen ('PROYEK', 'BUKTI_MILESTONE', 'LAPORAN_SURVEYOR') yang boleh ditampilkan kepada investor di halaman campaign. |
| [terlihat_investor](attributes/terlihat_investor_2.md) | Properti yang menandakan apakah kategori dokumen ini termasuk dalam TERLIHAT_INVESTOR. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memastikan tepat satu field induk yang terisi dan sesuai dengan ketentuan INDUK untuk kategori dokumen terpilih. |
| [may_be_read_by](methods/may_be_read_by.md) | Whether `user` may open this file through the media route. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
