# ReviewParticipant

A person who had a column in the Treasury review of a proposal when it was submitted.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ReviewParticipant
```

## Remarks

Written at `PaymentBatch.submit`, one row per person, so who they were stays true when the people who hold`REVIEW` change. From then on they answer in the review stage and keep their column in the matrix
(`PaymentBatch.review_participant_ids`, `review_stage_ids`). A proposal submitted before the review had several
columns has no row, and only its reviewer's column is kept (the reviewer's own review answers are what tell it
from a proposal nobody had a column in: `_reviewer_before_participants`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approves_too](attributes/approves_too.md) | Penanda boolean apakah peserta review memegang hak `FINALIZE` saat pengajuan sehingga sel matriksnya merupakan sel tahap approval. |
| [batch](attributes/batch.md) | Relasi foreign key ke `PaymentBatch` tempat pengguna berpartisipasi pada review Treasury. |
| [user](attributes/user.md) | Relasi foreign key ke pengguna yang memiliki kolom pada tahap review saat proposal diajukan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ReviewParticipant` dengan constraint unik pada pasangan `batch` dan `user`. |
