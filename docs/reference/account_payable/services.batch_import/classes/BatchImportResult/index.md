# BatchImportResult

Dataclass turunan `TableResult` yang menampung hasil pemrosesan daftar nomor pembayaran beserta batch tujuan, hitungan penautan, dan log impor.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`
- **Bases:** `TableResult`

```python
class BatchImportResult(errors: list[tuple[int | None, str]] = list(), problems: list[Problem] = list(), recorded: PaymentBatch | None = None, recorded_count: int = 0, draft: PaymentBatch | None = None, drafted: int = 0, tied: int = 0, remainders: int = 0, outcomes: list[Outcome] = list(), run: PaymentNumberImport | None = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [batch](attributes/batch.md) | The proposal the list went to, when it went to one place only: the draft, else the recorded proposal. |
| [draft](attributes/draft.md) | Instance `PaymentBatch` draft yang menerima nomor pembayaran belum posted, atau None bila tidak ada. |
| [drafted](attributes/drafted.md) | Jumlah baris installment yang berhasil ditambahkan ke proposal `draft`. |
| [outcomes](attributes/outcomes.md) | Daftar `Outcome` per nomor dalam urutan daftar masukan (kosong bila seluruh daftar ditolak). |
| [problems](attributes/problems.md) | Daftar `Problem` yang mencatat alasan suatu nomor atau seluruh daftar gagal ditambahkan. |
| [recorded](attributes/recorded.md) | Instance `PaymentBatch` berstatus recorded yang mencatat pembayaran posted, atau None bila tidak ada. |
| [recorded_count](attributes/recorded_count.md) | Jumlah pembayaran posted yang dicatat ke batch `recorded`. |
| [remainders](attributes/remainders.md) | Jumlah installment sisa baru yang dibuat saat penautan pembayaran posted. |
| [run](attributes/run.md) | Instance `PaymentNumberImport` log impor yang dibuat setelah daftar diproses. |
| [tied](attributes/tied.md) | Jumlah pembayaran posted yang berhasil ditautkan ke installment AP selama impor. |
| [unplaced](attributes/unplaced.md) | The numbers that were not added, each with its reason; the rest of the list went in. |
