# PaymentBatchEvent

One thing that happened to a proposal, who did it and when. Never edited or deleted.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatchEvent
```

## Remarks

The phase of a draft (`PaymentBatch.status`: 'draft' or 'reviewing') is read from the latest review event, and
who started the review (`PaymentBatch.reviewer`) from its `by`. No constraint limits how often a draft is
reviewed and returned.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [at](attributes/at.md) | Timestamp saat kejadian pada proposal dicatat. |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi (`by`,) yang di-prefetch oleh `audit.batch` sebelum penghapusan proposal. |
| [batch](attributes/batch.md) | Relasi foreign key ke `PaymentBatch` tempat peristiwa berlangsung. |
| [by](attributes/by.md) | Relasi foreign key ke pengguna pelaku peristiwa pada proposal. |
| [kind](attributes/kind.md) | Kode jenis peristiwa proposal (`REVIEW_STARTED`, `REVIEW_RETURNED`, atau `SUBMITTED`). |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | Daftar pasangan pilihan `(kode, label)` untuk field `kind`. |
| [REVIEW_KINDS](attributes/REVIEW_KINDS.md) | Tuple kode peristiwa fase review (`REVIEW_STARTED`, `REVIEW_RETURNED`) untuk menentukan status draft. |
| [REVIEW_RETURNED](attributes/REVIEW_RETURNED.md) | Konstanta kode peristiwa `'review_returned'` saat proposal dikembalikan ke status draft. |
| [REVIEW_STARTED](attributes/REVIEW_STARTED.md) | Konstanta kode peristiwa `'review_started'` saat draft dikunci untuk tahap review Treasury. |
| [SUBMITTED](attributes/SUBMITTED.md) | Konstanta kode peristiwa `'submitted'` saat proposal diajukan ke tahap persetujuan. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menyimpan baris peristiwa baru dan menolak pengubahan baris peristiwa yang sudah memiliki `pk` agar tetap append-only. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentBatchEvent` untuk urutan waktu (`at`, `pk`) dan indeks pada `batch`, `kind`, dan `at`. |
