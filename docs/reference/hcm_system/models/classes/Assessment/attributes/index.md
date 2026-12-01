# Attributes (Assessment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Waktu pembuatan catatan penilaian secara otomatis. |
| [final_grade](final_grade.md) | - | Nilai huruf akhir penilaian (S, A, B, C, atau D) yang bersifat opsional. |
| [GRADE_CHOICES](GRADE_CHOICES.md) | - | Tuple pilihan grade penilaian akhir dari S hingga D untuk field final_grade. |
| [staff](staff.md) | - | Relasi ForeignKey ke Staff yang dinilai. |
| [superordinate](superordinate.md) | - | Relasi ForeignKey opsional ke Staff atasan yang memberikan penilaian. |
| [updated_at](updated_at.md) | - | Waktu pembaruan terakhir catatan penilaian secara otomatis. |
