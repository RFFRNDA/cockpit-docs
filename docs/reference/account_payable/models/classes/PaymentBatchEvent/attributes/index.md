# Attributes (PaymentBatchEvent)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [at](at.md) | - | Timestamp saat kejadian pada proposal dicatat. |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi (`by`,) yang di-prefetch oleh `audit.batch` sebelum penghapusan proposal. |
| [batch](batch.md) | - | Relasi foreign key ke `PaymentBatch` tempat peristiwa berlangsung. |
| [by](by.md) | - | Relasi foreign key ke pengguna pelaku peristiwa pada proposal. |
| [kind](kind.md) | - | Kode jenis peristiwa proposal (`REVIEW_STARTED`, `REVIEW_RETURNED`, atau `SUBMITTED`). |
| [KIND_CHOICES](KIND_CHOICES.md) | - | Daftar pasangan pilihan `(kode, label)` untuk field `kind`. |
| [REVIEW_KINDS](REVIEW_KINDS.md) | - | Tuple kode peristiwa fase review (`REVIEW_STARTED`, `REVIEW_RETURNED`) untuk menentukan status draft. |
| [REVIEW_RETURNED](REVIEW_RETURNED.md) | - | Konstanta kode peristiwa `'review_returned'` saat proposal dikembalikan ke status draft. |
| [REVIEW_STARTED](REVIEW_STARTED.md) | - | Konstanta kode peristiwa `'review_started'` saat draft dikunci untuk tahap review Treasury. |
| [SUBMITTED](SUBMITTED.md) | - | Konstanta kode peristiwa `'submitted'` saat proposal diajukan ke tahap persetujuan. |
