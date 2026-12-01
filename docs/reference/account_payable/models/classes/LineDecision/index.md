# LineDecision

One person's approve/reject on one batch line in one stage: a cell of the matrix.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class LineDecision
```

## Remarks

The review stage is the cells of the people with a column in the Treasury review (`PaymentBatch.review_stage_ids`),
who go on changing them until the finalize; the approval stage is what the other members of the matrix answer once the
proposal is submitted, the finalizer's decision included. Hers is written only by her answer, or by `finalize` for the
lines she took the starting answers on. A person who holds both has a row in each, so who may review and who may
finalize stays a matter of Access Control and the two never read as one answer. The stage says whose column the
cell is in, not when it was written.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [APPROVAL](attributes/APPROVAL.md) | Konstanta tahap (`'approval'`) untuk keputusan pada fase persetujuan setelah proposal diajukan. |
| [approved](attributes/approved.md) | Nilai boolean keputusan pada sel approval matrix (`True` untuk setuju, `False` untuk tolak). |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi (`line__installment__ap_entry`, `decided_by`) yang di-prefetch oleh `audit.batch` sebelum penghapusan massal. |
| [carried](attributes/carried.md) | Is this a suggestion from her own earlier answer, not from what the others answered? |
| [decided_at](attributes/decided_at.md) | Timestamp pembaruan terakhir atas jawaban pada sel ini. |
| [decided_by](attributes/decided_by.md) | Relasi foreign key ke pengguna yang memberikan keputusan pada sel ini. |
| [line](attributes/line.md) | Relasi foreign key ke `PaymentBatchLine` yang dinilai. |
| [objects](attributes/objects.md) | Manager bawaan `LineDecision` yang menggunakan `LineDecisionQuerySet`. |
| [remark](attributes/remark.md) | Catatan penjelasan opsional dari penilai atas keputusan pada baris ini. |
| [REVIEW](attributes/REVIEW.md) | Konstanta tahap (`'review'`) untuk keputusan pada fase review Treasury. |
| [stage](attributes/stage.md) | Tahap keputusan (`REVIEW` atau `APPROVAL`) tempat sel ini berada. |
| [STAGE_CHOICES](attributes/STAGE_CHOICES.md) | Daftar pilihan tuple `(kode, label)` untuk field `stage`. |
| [suggested](attributes/suggested.md) | Penanda sumber jawaban saran yang tidak disimpan (`'agreed'`, `'earlier'`, atau string kosong untuk sel tersimpan). |
| [verdict](attributes/verdict.md) | 'approved' or 'rejected': the word the matrix and its PDF give the answer. |

## Methods

| Method | Description |
| :--- | :--- |
| [suggestion](methods/suggestion.md) | An answer `user_id` may press to make it hers: not saved, drawn only to her, never read as an answer. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `LineDecision` yang menjamin keunikan kombinasi `line`, `decided_by`, dan `stage`. |
