# AssessmentValue

Model skor penilaian per Criterion di dalam satu Assessment.

## Definition

- **Type:** Class
- **Namespace:** `hcm_system.models`
- **Bases:** `models.Model`

```python
class AssessmentValue
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assessment](attributes/assessment.md) | Relasi ForeignKey ke Assessment induk. |
| [criterion](attributes/criterion.md) | Relasi ForeignKey ke Criterion yang diberi skor. |
| [score](attributes/score.md) | Skor bilangan bulat antara 1 hingga 5 untuk kriteria terkait. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata AssessmentValue yang menetapkan UniqueConstraint pada kombinasi (assessment, criterion). |
