# Attributes (CashFlowEntryOverride)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [base_revenue_centre_code](base_revenue_centre_code.md) | - | CharField kode revenue center hasil perhitungan ETL saat override dibuat sebagai merge base. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu dibuatnya keputusan override. |
| [decided_by](decided_by.md) | - | CharField opsional nama pihak yang menetapkan keputusan override. |
| [reason](reason.md) | - | CharField opsional alasan penimpaan revenue center hasil ETL. |
| [revenue_centre](revenue_centre.md) | - | ForeignKey (`PROTECT`) ke `CenterData` sebagai revenue center pengganti yang ditetapkan manusia. |
| [source_id](source_id.md) | - | BigIntegerField primary key baris pada tabel sumber eksternal. |
| [source_table](source_table.md) | - | CharField nama tabel asal pada sistem sumber eksternal. |
| [split_index](split_index.md) | - | PositiveSmallIntegerField indeks pecahan entri dari satu baris sumber (default `0`). |
| [updated_at](updated_at.md) | - | DateTimeField (`auto_now=True`) waktu pembaruan terakhir baris override. |
