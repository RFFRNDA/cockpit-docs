# NotificationListView

Kotak pemberitahuan milik user yang sedang login.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ListView`

```python
class NotificationListView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel konteks 'notifikasi' yang menampung daftar pemberitahuan di template. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/notifications.html' untuk kotak pemberitahuan. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_queryset](methods/get_queryset.md) | Mengembalikan QuerySet kosong bila pengguna belum login, atau hingga 100 Notification terbaru milik persona.user_aktif. |
