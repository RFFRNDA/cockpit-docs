# Attributes (Obstacle)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [action_description](action_description.md) | - | Uraian tindakan penanganan yang telah diambil. |
| [how_mitigasi](how_mitigasi.md) | - | Rencana mitigasi atau penyelesaian kendala. |
| [how_much_cost_risk](how_much_cost_risk.md) | - | Perkiraan risiko biaya akibat kendala. |
| [is_resolved](is_resolved.md) | - | Penanda boolean apakah kendala sudah diselesaikan. |
| [pic](pic.md) | - | FK opsional ke `Pic` apabila penanggung jawabnya berupa tim, divisi, atau pihak tanpa akun. |
| [pic_label](pic_label.md) | - | Properti yang mengembalikan label PIC terbaca melalui helper `pic_label(self)`. |
| [pic_user](pic_user.md) | - | FK opsional ke akun pengguna yang bertanggung jawab atas kendala. |
| [project](project.md) | - | FK opsional ke `Project` pemilik kendala. |
| [what_isu](what_isu.md) | - | Ringkasan masalah atau kendala yang terjadi (`What`). |
| [when_dampak](when_dampak.md) | - | Waktu atau keterangan kapan dampak kendala terjadi (`When`). |
| [where_lokasi](where_lokasi.md) | - | Lokasi terjadinya kendala (`Where`). |
| [why_akar_masalah](why_akar_masalah.md) | - | Penjelasan akar penyebab kendala (`Why`). |
