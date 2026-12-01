# Attributes (MaterialCatalog)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [category](category.md) | - | Kode kategori komponen sesuai `CATEGORY_CHOICES` dengan bawaan `'HULL'`. |
| [CATEGORY_CHOICES](CATEGORY_CHOICES.md) | - | Daftar pilihan kategori rekayasa komponen pada `MaterialCatalog`. |
| [name](name.md) | - | Nama standar komponen atau material pada katalog teknik. |
| [part_no](part_no.md) | - | Nomor komponen atau kode unik IMPA/ISSA maupun ID galangan. |
| [required_societies](required_societies.md) | - | Relasi many-to-many ke `ClassSociety` melalui `MaterialClassRequirement`. |
| [specification](specification.md) | - | Uraian spesifikasi teknis bebas seperti dimensi, bobot, dan grade material. |
| [unit_of_measure](unit_of_measure.md) | - | Satuan pengukuran komponen pada katalog dengan bawaan `'pcs'`. |
