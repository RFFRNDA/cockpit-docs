# Attributes (BatchImportResult)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [batch](batch.md) | - | The proposal the list went to, when it went to one place only: the draft, else the recorded proposal. |
| [draft](draft.md) | `PaymentBatch \| None` | Instance `PaymentBatch` draft yang menerima nomor pembayaran belum posted, atau None bila tidak ada. |
| [drafted](drafted.md) | `int` | Jumlah baris installment yang berhasil ditambahkan ke proposal `draft`. |
| [outcomes](outcomes.md) | `list[Outcome]` | Daftar `Outcome` per nomor dalam urutan daftar masukan (kosong bila seluruh daftar ditolak). |
| [problems](problems.md) | `list[Problem]` | Daftar `Problem` yang mencatat alasan suatu nomor atau seluruh daftar gagal ditambahkan. |
| [recorded](recorded.md) | `PaymentBatch \| None` | Instance `PaymentBatch` berstatus recorded yang mencatat pembayaran posted, atau None bila tidak ada. |
| [recorded_count](recorded_count.md) | `int` | Jumlah pembayaran posted yang dicatat ke batch `recorded`. |
| [remainders](remainders.md) | `int` | Jumlah installment sisa baru yang dibuat saat penautan pembayaran posted. |
| [run](run.md) | `PaymentNumberImport \| None` | Instance `PaymentNumberImport` log impor yang dibuat setelah daftar diproses. |
| [tied](tied.md) | `int` | Jumlah pembayaran posted yang berhasil ditautkan ke installment AP selama impor. |
| [unplaced](unplaced.md) | - | The numbers that were not added, each with its reason; the rest of the list went in. |
