# ProjectRegionUpdateView

UpdateView untuk memperbarui wilayah, tingkat prioritas, dan catatan pada satu NationalConsolidatedProject.

## Definition

- **Type:** Class
- **Namespace:** `national_consolidator.views`
- **Bases:** `UpdateView`

```python
class ProjectRegionUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [fields](attributes/fields.md) | Daftar field yang dapat disunting pada form yaitu region, priority_level, dan notes. |
| [model](attributes/model.md) | Model NationalConsolidatedProject yang diperbarui oleh view ini. |
| [success_url](attributes/success_url.md) | URL tujuan pengalihan ke dashboard konsolidasi nasional setelah pembaruan berhasil. |
| [template_name](attributes/template_name.md) | Path template HTML pinishi/generic_form.html yang digunakan untuk form pembaruan. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyertakan judul form dengan nama proyek terkait ke dalam konteks template. |
