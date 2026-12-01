# ChatSession

One conversation: what one person asked in one module through one channel (the module's portal, or one WhatsApp group or private chat with the Cockpit Agent number), from the first question until they start a new chat or pause longer than `sessions.GAP`.

## Definition

- **Type:** Class
- **Namespace:** `secretary.models`
- **Bases:** `models.Model`

```python
class ChatSession
```

## Remarks

Its start and its last question are its exchanges' times, not columns of its own. A session is
deleted with its exchanges `sessions.RETENTION_DAYS` after its last question (`sessions.prune`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [channel](attributes/channel.md) | Kanal asal percakapan berupa portal modul, WhatsApp grup, atau WhatsApp pribadi. |
| [CHANNELS](attributes/CHANNELS.md) | Daftar pilihan kanal komunikasi yang tersedia untuk field channel. |
| [chat_id](attributes/chat_id.md) | Identitas JID chat WhatsApp (grup atau pribadi) milik sesi percakapan, atau string kosong untuk portal. |
| [chat_name](attributes/chat_name.md) | Nama subjek grup WhatsApp saat pertanyaan diterima. |
| [created_at](attributes/created_at.md) | Waktu pembuatan sesi percakapan secara otomatis. |
| [ended_at](attributes/ended_at.md) | Waktu saat pengguna mengakhiri sesi dengan memulai obrolan baru. |
| [guest](attributes/guest.md) | Identitas penanya di grup WhatsApp yang belum memiliki akun Cockpit. |
| [module](attributes/module.md) | Nama modul tempat percakapan berlangsung. |
| [user](attributes/user.md) | Pengguna Cockpit yang memiliki sesi percakapan ini, atau null untuk tamu WhatsApp. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata ChatSession dengan urutan terbaru lebih dulu serta index pada (user, module, -created_at). |
