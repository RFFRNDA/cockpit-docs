# UserStoryUpdateView

UpdateView untuk memperbarui satu UserStory menggunakan UserStoryForm dan kembali ke daftar story.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `BaseAgileUpdateView`

```python
class UserStoryUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form UserStoryForm yang digunakan untuk menyunting story. |
| [model](attributes/model.md) | Model UserStory yang diperbarui oleh view ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyetel list_url pada konteks ke rute agile:story_list. |
| [get_success_url](methods/get_success_url.md) | Menambahkan pesan sukses pembaruan lalu mengembalikan URL rute agile:story_list. |
