# Attributes (StageRead)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_cost](actual_cost.md) | `Decimal \| None` | Nominal realisasi biaya UPAS dari kolom `Realisasi Biaya UPAS`. |
| [document_status](document_status.md) | `str` | Teks status dokumen dari kolom `Status Dokumen` pada baris tahap UPAS. |
| [due_on](due_on.md) | `datetime.date` | Tanggal jatuh tempo tahap UPAS dari kolom `Jt Tempo UPAS`. |
| [estimated_cost](estimated_cost.md) | `Decimal \| None` | Nominal estimasi biaya UPAS dari kolom `Estimasi Biaya UPAS`. |
| [settled_on](settled_on.md) | `datetime.date \| None` | Tanggal pelunasan tahap UPAS dari kolom `Tanggal Pelunasan`, jika ada. |
| [settlement_amount](settlement_amount.md) | `Decimal \| None` | Nominal pelunasan tahap UPAS dari kolom `Nominal Settlement`, jika ada. |
| [started_on](started_on.md) | `datetime.date` | Tanggal mulai tahap UPAS dari kolom `Tanggal mulai UPAS`. |
