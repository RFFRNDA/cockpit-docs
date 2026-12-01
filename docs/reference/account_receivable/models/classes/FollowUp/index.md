# FollowUp

One entry in the log of collecting a document: a contact with the customer and what they promised, or an internal note, which may move the document to another stage without anyone being contacted.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class FollowUp
```

## Remarks

Tied to the ERP document by its id rather than to the local row: the sync deletes and remakes a document's row
when ERP sends it back to draft and posts it again, and the record of who was called and what was promised must
survive that. A follow-up whose document is gone from ERP stays, and shows again if the document comes back.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assignee](attributes/assignee.md) | - |
| [author](attributes/author.md) | - |
| [created_at](attributes/created_at.md) | - |
| [happened_on](attributes/happened_on.md) | - |
| [invoice](attributes/invoice.md) | - |
| [kind](attributes/kind.md) | - |
| [next_action_on](attributes/next_action_on.md) | - |
| [note](attributes/note.md) | - |
| [objects](attributes/objects.md) | - |
| [promised_amount](attributes/promised_amount.md) | - |
| [promised_on](attributes/promised_on.md) | - |
| [stage](attributes/stage.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | - |
| `Meta` | - |
| `Stage` | How far collecting a document got with this entry, in the order collection usually goes. |
