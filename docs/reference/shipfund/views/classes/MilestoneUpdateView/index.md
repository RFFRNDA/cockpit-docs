# MilestoneUpdateView

Membetulkan rencana satu tahap: namanya, bobotnya, tanggalnya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `UpdateView`

```python
class MilestoneUpdateView
```

## Remarks

Terbatas pada tahap yang belum pernah sampai ke surveyor, dan syaratnya
ditanyakan ke `Milestone.rencana_boleh_diubah` -- jawaban yang sama yang
dipakai halaman campaign memilih menampilkan tombolnya. Yang menolak tetap
view ini: tombol yang tidak dirender bukan kontrol akses.

Ia melayani dua bentuk kiriman, dan sengaja bukan dua view. Halaman form
penuh mengirim seluruh rencana tahapnya; isian bobot yang berdiri di baris
daftar tahap mengirim satu kolom saja dan menyebutkan dirinya lewat`bagian=bobot`. Gerbang pengajuan menuntut jumlah bobot seluruh tahap
mencapai 100%, dan membetulkan empat baris lewat empat halaman form adalah
cara tercepat membuat orang berhenti membetulkannya -- tapi jalur simpan
kedua berarti dua tempat yang harus sependapat soal aturannya, dan yang
lupa ikut berubah akan menerima data yang ditolak jalur satunya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BAGIAN_BOBOT](attributes/BAGIAN_BOBOT.md) | - |
| [form_class](attributes/form_class.md) | - |
| [hanya_bobot](attributes/hanya_bobot.md) | Kirimannya datang dari isian bobot di baris daftar, bukan dari form penuh? |
| [izin](attributes/izin.md) | - |
| [judul_halaman](attributes/judul_halaman.md) | - |
| [model](attributes/model.md) | - |
| [queryset](attributes/queryset.md) | - |
| [template_name](attributes/template_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [form_invalid](methods/form_invalid.md) | Isian di baris daftar memulangkan pesannya ke daftar itu. |
| [form_valid](methods/form_valid.md) | - |
| [get](methods/get.md) | - |
| [get_context_data](methods/get_context_data.md) | - |
| [get_form_class](methods/get_form_class.md) | - |
| [get_form_kwargs](methods/get_form_kwargs.md) | - |
| [get_success_url](methods/get_success_url.md) | - |
| [post](methods/post.md) | - |
