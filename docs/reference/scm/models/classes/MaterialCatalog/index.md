# MaterialCatalog

Master Engineering Registry for standard shipbuilding components. Maintained by the SCM app, referenced across all shipyard projects.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class MaterialCatalog
```

## Remarks

``specification`` is free text for people to read. The class societies a
component requires are rows of ``MaterialClassRequirement``: matching the
society codes inside the text read "COLREGs" as a Lloyd's Register rule.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | Kode kategori komponen sesuai `CATEGORY_CHOICES` dengan bawaan `'HULL'`. |
| [CATEGORY_CHOICES](attributes/CATEGORY_CHOICES.md) | Daftar pilihan kategori rekayasa komponen pada `MaterialCatalog`. |
| [name](attributes/name.md) | Nama standar komponen atau material pada katalog teknik. |
| [part_no](attributes/part_no.md) | Nomor komponen atau kode unik IMPA/ISSA maupun ID galangan. |
| [required_societies](attributes/required_societies.md) | Relasi many-to-many ke `ClassSociety` melalui `MaterialClassRequirement`. |
| [specification](attributes/specification.md) | Uraian spesifikasi teknis bebas seperti dimensi, bobot, dan grade material. |
| [unit_of_measure](attributes/unit_of_measure.md) | Satuan pengukuran komponen pada katalog dengan bawaan `'pcs'`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
