# Attributes (FlagReview)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [invoice](invoice.md) | - | ForeignKey (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [objects](objects.md) | - | Manager default `FlagReview` berbasis `GuardedQuerySet`. |
| [reason](reason.md) | - | TextField penjelasan peninjau mengapa flag watchlist pada dokumen dapat diterima. |
| [reviewed_at](reviewed_at.md) | - | DateTimeField (`auto_now_add=True`) waktu dilakukannya peninjauan flag. |
| [reviewed_by](reviewed_by.md) | - | ForeignKey (`PROTECT`) ke model user yang meninjau flag. |
| [rule](rule.md) | - | CharField kunci aturan watchlist (`watchlist.RULES`) yang ditinjau. |
