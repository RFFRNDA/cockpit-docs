# hcm_system.views

Menyediakan view dashboard HCM, unggah data dimensi dan staff, daftar serta pengeditan dimensi, dan formulir penilaian staff secara individual maupun batch.

## Definition

- **Type:** Module
- **Module:** HCM System
- **Namespace:** `hcm_system.views`

## Functions

| Function | Description |
| :--- | :--- |
| [assess_staff](functions/assess_staff.md) | Menampilkan dan memproses formulir penilaian per kriteria serta penetapan final_grade bagi seorang Staff dengan validasi kuota grade. |
| [batch_assessment](functions/batch_assessment.md) | Menampilkan daftar bawahan berpaginasi beserta ringkasan kuota grade dan memproses penyimpanan skor kriteria serta final_grade secara batch. |
| [daftar_staff_dengan_filter](functions/daftar_staff_dengan_filter.md) | Daftar staff dengan search, filter, dan halaman yang sedang terpasang. |
| [dashboard](functions/dashboard.md) | Menampilkan dashboard HCM berisi ringkasan kuota distribusi grade, capaian grade saat ini, serta daftar bawahan berfilter dan berpaginasi. |
| [dimension_edit](functions/dimension_edit.md) | Menampilkan dan memproses formulir penyuntingan satu Dimension beserta inline formset Criterion miliknya. |
| [dimension_list](functions/dimension_list.md) | Menampilkan daftar Dimension dan kriterianya secara berpaginasi dengan dukungan pencarian nama. |
| [upload_dimensions](functions/upload_dimensions.md) | Memproses unggahan berkas CSV untuk membuat Dimension baru dan menyisipkan Criterion secara massal. |
| [upload_staff_xlsx](functions/upload_staff_xlsx.md) | Memproses unggahan berkas Excel (.xlsx) untuk menyisipkan atau memperbarui data Staff secara massal berdasarkan employee_id. |
