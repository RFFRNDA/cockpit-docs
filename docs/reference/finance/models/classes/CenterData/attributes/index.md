# Attributes (CenterData)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | - | CharField kode unik center dalam bentuk kanonik huruf kecil. |
| [description](description.md) | - | TextField opsional keterangan tambahan untuk center. |
| [display_code](display_code.md) | - | Lihat :func:`displayed_code`. |
| [display_description](display_description.md) | - | Keterangan apa adanya. |
| [display_name](display_name.md) | - | Lihat :func:`_named`. |
| [is_main_project](is_main_project.md) | - | BooleanField penanda legacy proyek utama pada `CenterData` (default `False`). |
| [name](name.md) | - | CharField opsional nama tampilan center. |
| [objects](objects.md) | - | Manager default `CenterData` berbasis `GuardedQuerySet`. |
