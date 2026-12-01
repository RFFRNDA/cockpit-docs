# HeldDocumentFiling

The question a sender is answering about the files they sent to the Document Agent: where do these go.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class HeldDocumentFiling
```

## Remarks

One row per sender and WhatsApp chat (the constraint is what makes "the newest question wins"), read back only
for the same sender in the same chat. It holds the answers so far; the files wait in `HeldProjectDocument`.
A row is dropped after `secretary.sessions.GAP` of silence, and its files with it (`signals`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | - |
| [chat_id](attributes/chat_id.md) | - |
| [kind](attributes/kind.md) | - |
| [obstacle](attributes/obstacle.md) | - |
| [options](attributes/options.md) | - |
| [process_type](attributes/process_type.md) | - |
| [project](attributes/project.md) | - |
| [purchasing_plan](attributes/purchasing_plan.md) | - |
| [question](attributes/question.md) | - |
| [step](attributes/step.md) | - |
| [target](attributes/target.md) | The batch or the issue chosen, by its kind; None before the choice or once it is deleted. |
| [updated_at](attributes/updated_at.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |
| `Step` | - |
