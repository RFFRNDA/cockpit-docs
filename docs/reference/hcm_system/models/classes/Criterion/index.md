# Criterion

Model kriteria penilaian kinerja yang berada di bawah satu Dimension.

## Definition

- **Type:** Class
- **Namespace:** `hcm_system.models`
- **Bases:** `models.Model`

```python
class Criterion
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [description](attributes/description.md) | Deskripsi teks opsional mengenai kriteria penilaian. |
| [dimension](attributes/dimension.md) | Relasi ForeignKey ke Dimension induk dari kriteria. |
| [name](attributes/name.md) | Nama kriteria penilaian di dalam dimensinya. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata Criterion yang menetapkan UniqueConstraint pada kombinasi (dimension, name). |
