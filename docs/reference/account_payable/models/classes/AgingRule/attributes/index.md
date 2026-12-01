# Attributes (AgingRule)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [column](column.md) | - | Field pilihan kolom acuan umur AP (`received` atau `voucher`) yang berlaku sejak tanggal `starts_on`. |
| [COLUMN_FIELDS](COLUMN_FIELDS.md) | - | Pemetaan pilihan `AgingRule.Column` ke nama field tanggal pada `APEntry` (`treasury_received_date` atau `voucher_date`). |
| [DEFAULT_FIELD](DEFAULT_FIELD.md) | - | Nama field tanggal bawaan (`'treasury_received_date'`) ketika tidak ada `AgingRule` yang mencakup tanggal penerimaan AP. |
| [starts_on](starts_on.md) | - | Tanggal unik mulai berlakunya aturan penentuan kolom awal perhitungan umur AP pada baris ini. |
