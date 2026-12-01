# Epic

Model pengelompokan tema kerja besar dalam satu Project Scrum yang menaungi beberapa UserStory.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class Epic
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [color_code](attributes/color_code.md) | Kode warna hex untuk tag tampilan epic dengan bawaan #3B82F6. |
| [project](attributes/project.md) | Relasi ke Project Scrum pemilik epic. |
| [summary](attributes/summary.md) | Ringkasan deskriptif mengenai tema atau cakupan epic. |
| [title](attributes/title.md) | Judul epic. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | An epic moves to another project only once no story of the old one is filed under it. |
