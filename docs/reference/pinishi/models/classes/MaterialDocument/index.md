# MaterialDocument

Dokumen pendukung yang menempel ke satu batch material.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `FileNamesMixin`, `models.Model`

```python
class MaterialDocument
```

## Remarks

Terpisah dari `RelatedDocument`, yang menempel langsung ke project dan
dipakai tab MoM. Tab Documents tingkat project membaca lewat`purchasing_plan__project`, bukan lewat FK project langsung -- supaya
dokumen tidak pernah lepas dari material yang mengunggahnya, dan daftar
tingkat project tinggal agregat dari FK ini.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | - |
| [file](attributes/file.md) | - |
| [process_type](attributes/process_type.md) | - |
| [project](attributes/project.md) | - |
| [purchasing_plan](attributes/purchasing_plan.md) | - |
| [summary](attributes/summary.md) | - |
| [updated_at](attributes/updated_at.md) | - |
| [uploaded_by](attributes/uploaded_by.md) | - |
| [wa_message_id](attributes/wa_message_id.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
