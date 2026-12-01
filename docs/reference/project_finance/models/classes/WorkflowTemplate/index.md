# WorkflowTemplate

Model definisi template alur kerja per kombinasi `pillar` dan `pillar_class`.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowTemplate
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField kode unik template workflow. |
| [description](attributes/description.md) | TextField opsional penjelasan template workflow. |
| [is_active](attributes/is_active.md) | BooleanField penanda apakah template workflow aktif dipakai (default `True`). |
| [name](attributes/name.md) | CharField nama template workflow. |
| [pillar](attributes/pillar.md) | CharField pilihan `PillarType` yang ditangani oleh template workflow ini. |
| [pillar_class](attributes/pillar_class.md) | CharField opsional sub-klasifikasi pilar untuk membedakan template dalam satu pilar. |
| [version](attributes/version.md) | IntegerField nomor versi template workflow (default `1`). |

## Methods

| Method | Description |
| :--- | :--- |
| [active_for](methods/active_for.md) | The active template of (pillar, pillar_class), falling back to the pillar's '' class. |
| [active_with_nodes](methods/active_with_nodes.md) | ``(template, nodes in sequence)`` for one key, read once per key into ``cache``. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint parsial agar hanya ada satu template aktif per kombinasi `pillar` dan `pillar_class`. |
