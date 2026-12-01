# Attributes (Obstacle)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [action_description](action_description.md) | - | Uraian tindakan penanganan yang sudah dilakukan terhadap kendala. |
| [how_mitigasi](how_mitigasi.md) | - | Rencana mitigasi atau penanganan untuk mengatasi kendala. |
| [how_much_cost_risk](how_much_cost_risk.md) | - | Perkiraan dampak biaya atau nilai risiko dari kendala. |
| [is_resolved](is_resolved.md) | - | Penanda boolean apakah kendala sudah diselesaikan. |
| [pic](pic.md) | - | FK opsional ke `Pic` apabila penanggung jawab isu adalah pihak bernama tanpa akun maupun divisi. |
| [pic_label](pic_label.md) | - | Properti yang mengembalikan label PIC terbaca melalui helper `pic_label(self)`. |
| [pic_team](pic_team.md) | - | Pilihan divisi pemilik batch (`BatchOwner`) apabila isu ditangani oleh divisi. |
| [pic_user](pic_user.md) | - | FK opsional ke akun pengguna apabila penanggung jawab isu memiliki akun Cockpit. |
| [process_type](process_type.md) | - | Tahap pengadaan `BusinessProcess` opsional tempat kendala terjadi. |
| [project](project.md) | - | FK opsional ke `Project` tempat kendala tercatat. |
| [purchasing_plan](purchasing_plan.md) | - | FK opsional ke batch material `PurchasingPlan` yang terkait dengan kendala ini. |
| [stage_label](stage_label.md) | - | Nama tahap yang terbaca orang, atau None kalau tahapnya tidak diisi. |
| [what_isu](what_isu.md) | - | Ringkasan permasalahan atau kendala yang dihadapi (`What`). |
| [when_dampak](when_dampak.md) | - | Waktu atau keterangan kapan dampak kendala terasa (`When`). |
| [where_lokasi](where_lokasi.md) | - | Lokasi terjadinya kendala secara opsional (`Where`). |
| [why_akar_masalah](why_akar_masalah.md) | - | Penjelasan akar penyebab terjadinya kendala (`Why`). |
