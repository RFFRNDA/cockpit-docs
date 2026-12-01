# ObstacleCommentPenulisSaja

Ubah/hapus hanya untuk penulisnya, dan pulang ke panel isunya di dashboard.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `AuthorOnly`, `PulangKeProjectTerkait`

```python
class ObstacleCommentPenulisSaja
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model ObstacleComment yang dibatasi akses ubah/hapusnya hanya untuk penulis. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan bawaan ke 'issues'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL redirect dari posted_next atau panel diskusi isu terkait via url_panel_isu. |
