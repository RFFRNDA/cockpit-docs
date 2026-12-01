# TriggerAutoPRView

View endpoint untuk memicu perubahan status kebutuhan proyek menjadi PR terbuat.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `View`

```python
class TriggerAutoPRView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Mengubah status `SCMProjectRequirement` menjadi `'PR_GENERATED'` berdasarkan `requirement_id` pada JSON. |
