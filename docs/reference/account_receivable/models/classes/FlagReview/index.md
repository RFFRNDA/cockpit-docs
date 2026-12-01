# FlagReview

Someone checked one flag of the watchlist on one document and said why it may stand.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class FlagReview
```

## Remarks

A reviewed flag stops counting on the overview and in the filter until it is reopened, which deletes the review;
both are kept in the audit log. Tied to the ERP document by its id, as `FollowUp`, so it outlives the sync.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [invoice](attributes/invoice.md) | - |
| [objects](attributes/objects.md) | - |
| [reason](attributes/reason.md) | - |
| [reviewed_at](attributes/reviewed_at.md) | - |
| [reviewed_by](attributes/reviewed_by.md) | - |
| [rule](attributes/rule.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
