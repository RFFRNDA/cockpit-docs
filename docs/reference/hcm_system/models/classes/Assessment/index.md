# Assessment

Model penilaian kinerja seorang Staff oleh atasannya beserta nilai akhir (final_grade) dan waktu pencatatan.

## Definition

- **Type:** Class
- **Namespace:** `hcm_system.models`
- **Bases:** `models.Model`

```python
class Assessment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan catatan penilaian secara otomatis. |
| [final_grade](attributes/final_grade.md) | Nilai huruf akhir penilaian (S, A, B, C, atau D) yang bersifat opsional. |
| [GRADE_CHOICES](attributes/GRADE_CHOICES.md) | Tuple pilihan grade penilaian akhir dari S hingga D untuk field final_grade. |
| [staff](attributes/staff.md) | Relasi ForeignKey ke Staff yang dinilai. |
| [superordinate](attributes/superordinate.md) | Relasi ForeignKey opsional ke Staff atasan yang memberikan penilaian. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir catatan penilaian secara otomatis. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata Assessment dengan UniqueConstraint pada (staff, superordinate) saat superordinate tidak null. |
