# Attributes (DeletionPlan)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [answers](answers.md) | `tuple` | Tuple pasangan `(decided_by_id, batch_id)` dari seluruh jawaban `LineDecision` yang ikut terhapus bersama AP. |
| [lines](lines.md) | `tuple` | Tuple `PaymentBatchLine` yang akan dikeluarkan dari proposal saat AP terkait dihapus. |
| [manual_payments](manual_payments.md) | `tuple` | Tuple `ManualPayment` pada installment AP ini yang ikut terhapus bersama AP. |
| [manual_total](manual_total.md) | - | What the manual payments add up to, in the AP's own currency. |
| [proposals](proposals.md) | - | The proposals the lines leave, as ids in ascending order. |
| [token](token.md) | `str` | Digest SHA-256 atas baris proposal, jumlah jawaban, pembayaran manual, dan installment untuk menjaga konsistensi saat penghapusan. |
