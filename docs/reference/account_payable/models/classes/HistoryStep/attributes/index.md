# Attributes (HistoryStep)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [after_submit](after_submit.md) | `bool` | Penanda boolean apakah langkah jawaban pada riwayat ini ditulis setelah proposal diajukan. |
| [ANSWERED](ANSWERED.md) | - | Konstanta jenis langkah riwayat (`'answered'`) untuk agregasi jawaban satu orang pada satu tahap. |
| [approved](approved.md) | `int` | Jumlah baris yang disetujui dalam langkah jawaban pada riwayat. |
| [at](at.md) | `object` | Timestamp terjadinya langkah riwayat proposal. |
| [by](by.md) | `object` | Pengguna yang melakukan tindakan atau menjawab baris pada langkah riwayat. |
| [CREATED](CREATED.md) | - | Konstanta jenis langkah riwayat (`'created'`) untuk pembuatan proposal. |
| [FINALIZED](FINALIZED.md) | - | Konstanta jenis langkah riwayat (`'finalized'`) untuk penutupan akhir proposal. |
| [kind](kind.md) | `str` | Kode jenis langkah riwayat (`CREATED`, `FINALIZED`, `ANSWERED`, atau jenis `PaymentBatchEvent`). |
| [rejected](rejected.md) | `int` | Jumlah baris yang ditolak dalam langkah jawaban pada riwayat. |
| [stage](stage.md) | `str` | Tahap keputusan tempat jawaban diberikan, atau string kosong untuk langkah non-jawaban. |
