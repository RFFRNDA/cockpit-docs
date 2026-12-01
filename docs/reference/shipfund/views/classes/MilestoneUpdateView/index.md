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
| [BAGIAN_BOBOT](attributes/BAGIAN_BOBOT.md) | Nilai penanda 'bobot' yang menandakan kiriman POST hanya memperbarui bobot milestone dari baris daftar. |
| [form_class](attributes/form_class.md) | Kelas formulir bawaan MilestoneForm untuk menyunting seluruh rencana milestone. |
| [hanya_bobot](attributes/hanya_bobot.md) | Kirimannya datang dari isian bobot di baris daftar, bukan dari form penuh? |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.CAMPAIGNS yang membatasi penyuntingan rencana milestone. |
| [judul_halaman](attributes/judul_halaman.md) | Judul halaman 'Edit Milestone' yang ditampilkan pada formulir penyuntingan tahap. |
| [model](attributes/model.md) | Kelas model Milestone yang disunting oleh view ini. |
| [queryset](attributes/queryset.md) | QuerySet Milestone dengan select_related pada campaign untuk efisiensi kueri. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/milestone_form.html' untuk halaman penyuntingan rencana milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_invalid](methods/form_invalid.md) | Isian di baris daftar memulangkan pesannya ke daftar itu. |
| [form_valid](methods/form_valid.md) | Menyimpan pembaruan rencana atau bobot milestone lalu menampilkan pesan sukses sesuai mode penyuntingan. |
| [get](methods/get.md) | Memeriksa status rencana melalui _tertutup sebelum menampilkan formulir penyuntingan milestone. |
| [get_context_data](methods/get_context_data.md) | Menyertakan objek campaign dan view ke dalam konteks template penyuntingan milestone. |
| [get_form_class](methods/get_form_class.md) | Memilih MilestoneBobotForm apabila hanya_bobot bernilai True, atau MilestoneForm untuk penyuntingan penuh. |
| [get_form_kwargs](methods/get_form_kwargs.md) | Menyisipkan campaign terkait ke argumen form untuk validasi bobot dan urutan. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL detail campaign dengan akhiran JANGKAR_MILESTONE setelah penyimpanan berhasil. |
| [post](methods/post.md) | Memeriksa batas penyuntingan melalui _tertutup sebelum memproses pembaruan milestone. |
