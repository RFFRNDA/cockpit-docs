# HistoryStep

One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class HistoryStep
```

## Remarks

`kind` is `CREATED`, `FINALIZED`, a `PaymentBatchEvent` kind, or `ANSWERED`: one person's answers in one `stage`
of `LineDecision`, written before or after the submit (`after_submit`), with the `approved` and `rejected` counts
and `at` the last time she wrote one. Only the latest answer per line is stored, so an answer changed later shows once.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [after_submit](attributes/after_submit.md) | Penanda boolean apakah langkah jawaban pada riwayat ini ditulis setelah proposal diajukan. |
| [ANSWERED](attributes/ANSWERED.md) | Konstanta jenis langkah riwayat (`'answered'`) untuk agregasi jawaban satu orang pada satu tahap. |
| [approved](attributes/approved.md) | Jumlah baris yang disetujui dalam langkah jawaban pada riwayat. |
| [at](attributes/at.md) | Timestamp terjadinya langkah riwayat proposal. |
| [by](attributes/by.md) | Pengguna yang melakukan tindakan atau menjawab baris pada langkah riwayat. |
| [CREATED](attributes/CREATED.md) | Konstanta jenis langkah riwayat (`'created'`) untuk pembuatan proposal. |
| [FINALIZED](attributes/FINALIZED.md) | Konstanta jenis langkah riwayat (`'finalized'`) untuk penutupan akhir proposal. |
| [kind](attributes/kind.md) | Kode jenis langkah riwayat (`CREATED`, `FINALIZED`, `ANSWERED`, atau jenis `PaymentBatchEvent`). |
| [rejected](attributes/rejected.md) | Jumlah baris yang ditolak dalam langkah jawaban pada riwayat. |
| [stage](attributes/stage.md) | Tahap keputusan tempat jawaban diberikan, atau string kosong untuk langkah non-jawaban. |
