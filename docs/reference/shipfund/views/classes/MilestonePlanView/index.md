# MilestonePlanView

Project owner merencanakan satu tahap fisik pada campaign miliknya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `CreateView`

```python
class MilestonePlanView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas formulir MilestoneForm yang dipakai untuk merencanakan tahap milestone baru. |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.CAMPAIGNS yang membatasi perencanaan tahap milestone. |
| [judul_halaman](attributes/judul_halaman.md) | Judul halaman 'Plan Milestone' untuk template formulir perencanaan tahap. |
| [model](attributes/model.md) | Kelas model Milestone yang dibuat oleh view ini. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/milestone_form.html' untuk formulir perencanaan milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [dispatch](methods/dispatch.md) | Memuat objek Campaign target berdasarkan parameter pk sebelum memproses permintaan. |
| [form_valid](methods/form_valid.md) | Mengaitkan milestone baru ke campaign terkait, menyimpannya, dan menampilkan pesan sukses. |
| [get](methods/get.md) | Memeriksa izin perencana lewat refuse_unless_planner sebelum merender formulir penambahan milestone. |
| [get_context_data](methods/get_context_data.md) | Menambahkan objek campaign dan view ke konteks template formulir milestone. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyisipkan objek campaign ke argumen MilestoneForm untuk validasi bobot dan urutan. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal field urutan berdasarkan urutan milestone terakhir ditambah satu. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL detail campaign beserta JANGKAR_MILESTONE setelah milestone berhasil ditambahkan. |
| [post](methods/post.md) | Memeriksa izin perencana lewat refuse_unless_planner sebelum memproses pengiriman formulir milestone. |
