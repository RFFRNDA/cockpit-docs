# Functions (audit.views)

| Function | Description |
| :--- | :--- |
| [log](log.md) | Halaman audit log. |
| [log_entries](log_entries.md) | Every row of the log, newest first. |
| [log_rows](log_rows.md) | Region tabelnya saja, diambil halamannya lewat htmx saat nomor halaman diklik. |
| [log_table_spec](log_table_spec.md) | Deklarasi tabel audit log. |
| [may_read_log](may_read_log.md) | Whether `user` may read what other people did: whoever may open the audit module, which no role names, so the one who holds `*` and whoever has been given it by grant. |
| [newest_first](newest_first.md) | `entries`, newest first, with what a page prints of each read in the same query: without `select_related` a page of 25 rows pays 51 queries. |
| [prepare_row](prepare_row.md) | Satu `LogEntry` jadi satu :class:`LogRow`. |
| [recent_rows](recent_rows.md) | The newest `limit` rows as `LogRow`s, of everyone or of `actor` alone. |
