# Bug

Defects linked to Stories or discovered during testing.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class Bug
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assigned_to](attributes/assigned_to.md) | Relasi opsional ke pengguna yang ditugaskan memperbaiki bug. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah bug sudah terselesaikan dengan nilai bawaan False. |
| [project](attributes/project.md) | Relasi ke Project Scrum pemilik bug. |
| [reported_by](attributes/reported_by.md) | Relasi ke pengguna yang melaporkan bug. |
| [reproduction_steps](attributes/reproduction_steps.md) | Langkah-langkah teks untuk mereproduksi bug. |
| [severity](attributes/severity.md) | Tingkat keparahan bug berdasarkan Bug.Severity dengan bawaan Medium. |
| [title](attributes/title.md) | Judul ringkas bug. |
| [user_story](attributes/user_story.md) | Relasi opsional ke UserStory yang terkait dengan bug. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | A bug filed against a story belongs to that story's project. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Severity` | Pilihan tingkat keparahan bug yaitu Low, Medium, High, dan Blocker. |
