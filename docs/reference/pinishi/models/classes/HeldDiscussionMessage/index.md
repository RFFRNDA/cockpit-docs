# HeldDiscussionMessage

A WhatsApp message the Diskusi Agent holds until its sender says which project it is for.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldDiscussionMessage
```

## Remarks

One row per held WhatsApp message, read back only for the same sender in the same chat, so one person's
"ya" never releases another's. Past `discussion_agent.HOLD_FOR` a row loses its file, and goes when its
sender writes again and is told it was not sent. A file goes with its row (`signals`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | - |
| [chat_id](attributes/chat_id.md) | - |
| [created_at](attributes/created_at.md) | - |
| [file](attributes/file.md) | - |
| [message](attributes/message.md) | - |
| [wa_message_id](attributes/wa_message_id.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
