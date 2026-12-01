# Attributes (MilestoneUpdateView)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [BAGIAN_BOBOT](BAGIAN_BOBOT.md) | - | Nilai penanda 'bobot' yang menandakan kiriman POST hanya memperbarui bobot milestone dari baris daftar. |
| [form_class](form_class.md) | - | Kelas formulir bawaan MilestoneForm untuk menyunting seluruh rencana milestone. |
| [hanya_bobot](hanya_bobot.md) | - | Kirimannya datang dari isian bobot di baris daftar, bukan dari form penuh? |
| [izin](izin.md) | - | Tuple scope izin kemampuan.CAMPAIGNS yang membatasi penyuntingan rencana milestone. |
| [judul_halaman](judul_halaman.md) | - | Judul halaman 'Edit Milestone' yang ditampilkan pada formulir penyuntingan tahap. |
| [model](model.md) | - | Kelas model Milestone yang disunting oleh view ini. |
| [queryset](queryset.md) | - | QuerySet Milestone dengan select_related pada campaign untuk efisiensi kueri. |
| [template_name](template_name.md) | - | Path template HTML 'shipfund/milestone_form.html' untuk halaman penyuntingan rencana milestone. |
