# ReviewQueueView

Empat antrean yang menunggu keputusan, semuanya di satu halaman.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `TemplateView`

```python
class ReviewQueueView
```

## Remarks

Campaign yang menunggu review, investor yang menunggu verifikasi KYC, tahap
fisik yang menunggu surveyor, dan pencairan yang menunggu persetujuan. Empat
halaman terpisah berarti tiga di antaranya jarang dibuka -- dan yang
tertinggal justru antrean yang paling sepi, yang berarti orang yang menunggu
di sana menunggu paling lama.

**Halaman ini dibuka tiga kemampuan, dan tiap pemegang hanya melihat antrean
miliknya.** Yang meninjau campaign melihat campaign dan investor; yang
menyetujui pencairan melihat permintaannya; yang memeriksa tahap fisik
melihat tahap yang diajukan. Orang yang memegang dua atau tiga kemampuan itu
melihat antrean masing-masing di satu halaman -- tidak ada halaman kedua dan
tidak ada cabang menurut nama pekerjaan. Yang disaring **isinya**, bukan
halamannya: antrean yang bukan haknya tidak ikut disusun di sini, jadi tidak
ada queryset yang terlanjur berjalan lalu disembunyikan template.

Barisnya tidak disaring lagi ke campaign yang surveyor-nya orang ini.`MilestoneVerifyView` menerima setiap pemegang kemampuan memeriksa untuk
setiap tahap, dan antrean yang lebih sempit dari penjaganya justru bentuk
yang dihindari modul ini: yang disembunyikan tetap bisa dibuka lewat URL,
dan daftar yang berbeda pendapat dengan penjaganya cuma terlihat saat
diklik.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple tiga scope izin (REVIEW, DISBURSEMENT_APPROVE, VERIFICATION) yang membuka akses antrean peninjauan. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/review.html' untuk halaman antrean keputusan. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyusun antrean milestone menunggu verifikasi, campaign menunggu review, investor menunggu KYC, serta pengajuan pencairan diajukan dan disetujui sesuai kemampuan yang dipegang pelaku. |
