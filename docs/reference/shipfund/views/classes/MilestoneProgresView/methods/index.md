# Methods (MilestoneProgresView)

| Method | Description |
| :--- | :--- |
| [get](get.md) | Memuat milestone, memeriksa kelayakan pelaporan campaign melalui _belum_dibangun, lalu merender MilestoneProgresForm. |
| [milestone](milestone.md) | Mengambil objek Milestone beserta select_related campaign berdasarkan pk atau mengembalikan 404. |
| [post](post.md) | Memvalidasi status campaign dan tahap, memproses MilestoneProgresForm, memeriksa syarat pengajuan ke surveyor bila ajukan bernilai '1', lalu menyimpan progres serta mengirim notifikasi bila diajukan. |
| [render](render.md) | Mengembalikan TemplateResponse berisi milestone, campaign, MilestoneProgresForm, DocumentForm, dan flag izin pengelola bukti. |
