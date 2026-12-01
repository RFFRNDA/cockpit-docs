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
| [invoice](attributes/invoice.md) | ForeignKey (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [objects](attributes/objects.md) | Manager default `FlagReview` berbasis `GuardedQuerySet`. |
| [reason](attributes/reason.md) | TextField penjelasan peninjau mengapa flag watchlist pada dokumen dapat diterima. |
| [reviewed_at](attributes/reviewed_at.md) | DateTimeField (`auto_now_add=True`) waktu dilakukannya peninjauan flag. |
| [reviewed_by](attributes/reviewed_by.md) | ForeignKey (`PROTECT`) ke model user yang meninjau flag. |
| [rule](attributes/rule.md) | CharField kunci aturan watchlist (`watchlist.RULES`) yang ditinjau. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan terbaru dulu (`-reviewed_at`) serta unique constraint pada pasangan `invoice` dan `rule`. |
