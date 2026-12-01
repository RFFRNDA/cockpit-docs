# Attributes (LineDecision)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [APPROVAL](APPROVAL.md) | - | Konstanta tahap (`'approval'`) untuk keputusan pada fase persetujuan setelah proposal diajukan. |
| [approved](approved.md) | - | Nilai boolean keputusan pada sel approval matrix (`True` untuk setuju, `False` untuk tolak). |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi (`line__installment__ap_entry`, `decided_by`) yang di-prefetch oleh `audit.batch` sebelum penghapusan massal. |
| [carried](carried.md) | - | Is this a suggestion from her own earlier answer, not from what the others answered? |
| [decided_at](decided_at.md) | - | Timestamp pembaruan terakhir atas jawaban pada sel ini. |
| [decided_by](decided_by.md) | - | Relasi foreign key ke pengguna yang memberikan keputusan pada sel ini. |
| [line](line.md) | - | Relasi foreign key ke `PaymentBatchLine` yang dinilai. |
| [objects](objects.md) | - | Manager bawaan `LineDecision` yang menggunakan `LineDecisionQuerySet`. |
| [remark](remark.md) | - | Catatan penjelasan opsional dari penilai atas keputusan pada baris ini. |
| [REVIEW](REVIEW.md) | - | Konstanta tahap (`'review'`) untuk keputusan pada fase review Treasury. |
| [stage](stage.md) | - | Tahap keputusan (`REVIEW` atau `APPROVAL`) tempat sel ini berada. |
| [STAGE_CHOICES](STAGE_CHOICES.md) | - | Daftar pilihan tuple `(kode, label)` untuk field `stage`. |
| [suggested](suggested.md) | - | Penanda sumber jawaban saran yang tidak disimpan (`'agreed'`, `'earlier'`, atau string kosong untuk sel tersimpan). |
| [verdict](verdict.md) | - | 'approved' or 'rejected': the word the matrix and its PDF give the answer. |
