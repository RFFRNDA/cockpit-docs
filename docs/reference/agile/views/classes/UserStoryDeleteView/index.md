# UserStoryDeleteView

DeleteView untuk menghapus satu instance UserStory dan kembali ke daftar story.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `BaseAgileDeleteView`

```python
class UserStoryDeleteView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Model UserStory yang dihapus oleh view ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyetel list_url pada konteks ke rute agile:story_list. |
| [get_success_url](methods/get_success_url.md) | Menambahkan pesan sukses penghapusan lalu mengembalikan URL rute agile:story_list. |
