# UserStory

Model User Story dalam satu Project Scrum yang dapat dikaitkan ke Epic, Sprint, prioritas, status alur kerja, story points, dan assignee.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class UserStory
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [acceptance_criteria](attributes/acceptance_criteria.md) | Kriteria penerimaan opsional untuk menyatakan story selesai. |
| [assignee](attributes/assignee.md) | Relasi opsional ke pengguna yang ditugaskan mengerjakan story. |
| [description](attributes/description.md) | Deskripsi User Story dengan panduan format role, goal, dan benefit. |
| [epic](attributes/epic.md) | Relasi opsional ke Epic yang menaungi story. |
| [priority](attributes/priority.md) | Tingkat prioritas story berdasarkan UserStory.Priority dengan bawaan Medium. |
| [project](attributes/project.md) | Relasi ke Project Scrum pemilik story. |
| [sprint](attributes/sprint.md) | Relasi opsional ke Sprint yang menjadwalkan story. |
| [status](attributes/status.md) | Status pengerjaan story berdasarkan UserStory.Status dengan bawaan Backlog. |
| [story_points](attributes/story_points.md) | Estimasi bobot story points dengan nilai bawaan 0. |
| [title](attributes/title.md) | Judul ringkas User Story. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | The epic and sprint of a story belong to the story's own project. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk menetapkan verbose_name_plural menjadi User Stories. |
| `Priority` | Pilihan prioritas story yaitu Low, Medium, High, dan Critical. |
| `Status` | Pilihan status papan story yaitu Backlog, Ready for Sprint, In Progress, In Review / Testing, dan Done. |
