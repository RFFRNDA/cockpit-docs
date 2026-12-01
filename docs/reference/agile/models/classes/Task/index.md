# Task

Sub-tasks assigned to developers within a User Story.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class Task
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assigned_to](attributes/assigned_to.md) | Relasi opsional ke pengguna yang ditugaskan mengerjakan task. |
| [estimated_hours](attributes/estimated_hours.md) | Perkiraan durasi pengerjaan task dalam satuan jam dengan bawaan 0.00. |
| [is_completed](attributes/is_completed.md) | Penanda boolean apakah task sudah selesai dengan bawaan False. |
| [task_type](attributes/task_type.md) | Jenis pekerjaan task berdasarkan Task.TaskType dengan bawaan Development. |
| [title](attributes/title.md) | Judul task. |
| [user_story](attributes/user_story.md) | Relasi ke UserStory induk yang dipecah menjadi task ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `TaskType` | Pilihan jenis task yaitu Development, Testing/QA, Documentation, dan Deployment/DevOps. |
