# Attributes (Package)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [cost](cost.md) | - | Estimasi nilai biaya komponen atau paket pekerjaan pada campaign. |
| [description](description.md) | - | Penjelasan teks opsional mengenai rincian package biaya. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` pemilik package. |
| [name](name.md) | - | Nama package atau komponen biaya dalam campaign. |
| [status](status.md) | - | DISBURSED once a linked milestone is paid out, ALLOCATED while one is approved. |
| [STATUS_LABELS](STATUS_LABELS.md) | - | Peta label tampilan terjemahan untuk setiap nilai `status` pada package (`PENDING`, `ALLOCATED`, `DISBURSED`). |
