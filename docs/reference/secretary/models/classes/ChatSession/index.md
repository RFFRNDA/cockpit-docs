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
| [channel](attributes/channel.md) | - |
| [CHANNELS](attributes/CHANNELS.md) | - |
| [chat_id](attributes/chat_id.md) | - |
| [chat_name](attributes/chat_name.md) | - |
| [created_at](attributes/created_at.md) | - |
| [ended_at](attributes/ended_at.md) | - |
| [guest](attributes/guest.md) | - |
| [module](attributes/module.md) | - |
| [user](attributes/user.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
