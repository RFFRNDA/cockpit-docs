# AnswerPlan

What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class AnswerPlan
```

## Remarks

`total` lines are in scope. Of them `fresh` have no answer yet, `changed` hold the opposite answer and are
rewritten, `same` already hold this answer and stay untouched, and `skipped` are lines ERP paid or cancelled that
an approval cannot touch (`decide` refuses them). An answer with a remark also rewrites the remark of the `same`
lines whose remark differs, which are then `reworded` and no longer `same`. `token` digests the set and what each
line holds now, the remark it holds included: posted back, it makes the click write what the person read.`write` are the lines written.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [changed](attributes/changed.md) | Jumlah baris dalam cakupan yang sebelumnya memegang jawaban berlawanan dan akan diubah ke jawaban baru. |
| [covered](attributes/covered.md) | The lines that hold this answer when it is done: all but the ones skipped. |
| [fresh](attributes/fresh.md) | Jumlah baris dalam cakupan yang belum memiliki jawaban sama sekali. |
| [reworded](attributes/reworded.md) | Jumlah baris dengan jawaban sama yang catatan (`remark`) miliknya berubah karena catatan baru diberikan. |
| [same](attributes/same.md) | Jumlah baris yang sudah memegang jawaban serta catatan yang sama dan dibiarkan tidak berubah. |
| [skipped](attributes/skipped.md) | Jumlah baris yang dilewati karena pembayarannya sudah dibayar atau dibatalkan di ERP. |
| [token](attributes/token.md) | Digest SHA-256 atas daftar baris, statusnya, dan jawaban saat ini untuk memvalidasi konsistensi sebelum penulisan massal. |
| [total](attributes/total.md) | Jumlah seluruh baris proposal yang tercakup dalam rencana jawaban massal. |
| [write](attributes/write.md) | Tuple berisi ID baris yang akan ditulis atau diperbarui keputusannya. |
| [writes](attributes/writes.md) | Properti yang mengembalikan jumlah baris yang mengalami perubahan keputusan atau catatan (`fresh + changed + reworded`). |
