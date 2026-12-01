# Obstacle

Model kendala atau isu proyek yang dapat tertaut ke batch material dan mendukung alur komentar tim maupun BoD.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `IssueThreads`, `models.Model`

```python
class Obstacle
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action_description](attributes/action_description.md) | Uraian tindakan penanganan yang sudah dilakukan terhadap kendala. |
| [how_mitigasi](attributes/how_mitigasi.md) | Rencana mitigasi atau penanganan untuk mengatasi kendala. |
| [how_much_cost_risk](attributes/how_much_cost_risk.md) | Perkiraan dampak biaya atau nilai risiko dari kendala. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah kendala sudah diselesaikan. |
| [pic](attributes/pic.md) | FK opsional ke `Pic` apabila penanggung jawab isu adalah pihak bernama tanpa akun maupun divisi. |
| [pic_label](attributes/pic_label.md) | Properti yang mengembalikan label PIC terbaca melalui helper `pic_label(self)`. |
| [pic_team](attributes/pic_team.md) | Pilihan divisi pemilik batch (`BatchOwner`) apabila isu ditangani oleh divisi. |
| [pic_user](attributes/pic_user.md) | FK opsional ke akun pengguna apabila penanggung jawab isu memiliki akun Cockpit. |
| [process_type](attributes/process_type.md) | Tahap pengadaan `BusinessProcess` opsional tempat kendala terjadi. |
| [project](attributes/project.md) | FK opsional ke `Project` tempat kendala tercatat. |
| [purchasing_plan](attributes/purchasing_plan.md) | FK opsional ke batch material `PurchasingPlan` yang terkait dengan kendala ini. |
| [stage_label](attributes/stage_label.md) | Nama tahap yang terbaca orang, atau None kalau tahapnya tidak diisi. |
| [what_isu](attributes/what_isu.md) | Ringkasan permasalahan atau kendala yang dihadapi (`What`). |
| [when_dampak](attributes/when_dampak.md) | Waktu atau keterangan kapan dampak kendala terasa (`When`). |
| [where_lokasi](attributes/where_lokasi.md) | Lokasi terjadinya kendala secara opsional (`Where`). |
| [why_akar_masalah](attributes/why_akar_masalah.md) | Penjelasan akar penyebab terjadinya kendala (`Why`). |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa `purchasing_plan` yang dipilih berasal dari `project` yang sama. |
| [save](methods/save.md) | Menyelaraskan `project_id` mengikuti proyek milik `purchasing_plan` jika terisi lalu menyimpan baris. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan constraint agar maksimal hanya satu kolom PIC (`pic`, `pic_user`, atau `pic_team`) yang terisi. |
