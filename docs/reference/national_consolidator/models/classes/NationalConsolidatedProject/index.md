# NationalConsolidatedProject

Model pemetaan one-to-one antara Project Pinishi dengan wilayah, tingkat prioritas, dan catatan konsolidasi.

## Definition

- **Type:** Class
- **Namespace:** `national_consolidator.models`
- **Bases:** `models.Model`

```python
class NationalConsolidatedProject
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [last_consolidated_at](attributes/last_consolidated_at.md) | Waktu pembaruan terakhir data konsolidasi yang diperbarui otomatis. |
| [notes](attributes/notes.md) | Catatan opsional untuk proyek terkonsolidasi. |
| [priority_level](attributes/priority_level.md) | Tingkat prioritas proyek yaitu HIGH, MEDIUM, atau LOW dengan bawaan MEDIUM. |
| [project](attributes/project.md) | Relasi one-to-one ke model Project pada modul pinishi. |
| [region](attributes/region.md) | Wilayah konsolidasi proyek berdasarkan RegionChoices dengan bawaan WESTERN. |
