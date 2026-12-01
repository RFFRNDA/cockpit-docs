# HeldDiscussionChoice

One numbered project a held message's sender was offered: "2" picks position 2, "ya" the only one.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldDiscussionChoice
```

## Remarks

Rows, not a list on the held message, so the number the sender reads is the project they get even when
their projects' order changes before they answer.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [held](attributes/held.md) | FK ke pesan diskusi WhatsApp yang ditahan (`HeldDiscussionMessage`). |
| [own](attributes/own.md) | Penanda boolean apakah proyek pilihan ini termasuk daftar proyek milik pengirim. |
| [position](attributes/position.md) | Nomor urut pilihan proyek yang ditawarkan kepada pengirim pesan. |
| [project](attributes/project.md) | FK ke `Project` yang ditawarkan pada posisi pilihan ini. |
| [reply_to](attributes/reply_to.md) | FK opsional ke `ProjectDiscussionMessage` notifikasi yang sedang dibalas oleh pesan tertahan ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` yang mengurutkan pilihan menurut `position` dan mewajibkan keunikan pasangan `held` dan `position`. |
