# ProjectDiscussionMessage

Pesan obrolan tim di kartu Diskusi tab Overview, satu utas per project.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class ProjectDiscussionMessage
```

## Remarks

Penulis disimpan sebagai FK: sisi bubble ditentukan dari penulisnya, dan
username yang berganti tidak boleh memindahkan pesan lama ke sisi orang lain.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ATTACHED](attributes/ATTACHED.md) | - |
| [author](attributes/author.md) | - |
| [created_at](attributes/created_at.md) | - |
| [edited_at](attributes/edited_at.md) | - |
| [message](attributes/message.md) | - |
| [needs_text](attributes/needs_text.md) | A message must say something unless it carries a file, as a picture or voice note is sent. |
| [project](attributes/project.md) | - |
| [reply_to](attributes/reply_to.md) | - |
| [SNIPPET](attributes/SNIPPET.md) | - |
| [snippet](attributes/snippet_2.md) | - |
| [wa_message_id](attributes/wa_message_id.md) | - |
