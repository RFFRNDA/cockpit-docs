# Methods (MilestoneVerifyView)

| Method | Description |
| :--- | :--- |
| [get](get.md) | Memeriksa apakah tahap berstatus siap periksa lewat _belum_diajukan lalu merender MilestoneVerifikasiForm kosong. |
| [milestone](milestone.md) | Mengambil objek Milestone beserta select_related campaign dan prefetch_related dokumen berdasarkan pk. |
| [post](post.md) | Memeriksa status pengajuan milestone, memvalidasi MilestoneVerifikasiForm sesuai keputusan lulus atau tolak, menyimpan status TERVERIFIKASI atau DITOLAK beserta jejak surveyor, lalu mengirim notifikasi. |
| [render](render.md) | Mengembalikan TemplateResponse berisi milestone, campaign, form verifikasi, DocumentForm, daftar bukti, dan flag may_upload_report. |
