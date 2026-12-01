# audit.views

Halaman audit log: satu tabel, dua pemanggil.

## Definition

- **Type:** Module
- **Module:** Audit
- **Namespace:** `audit.views`

## Remarks

Halamannya dan endpoint paginasinya merakit konteks dari fungsi yang sama
(:func:`_log_context`) dan merender partial tabel yang sama, jadi tabel yang
dikirim saat halaman dibuka dan tabel yang mendarat saat nomor halaman diklik
tidak bisa berbeda bentuk -- alasan lengkapnya di md_files/design/06 §2.

Siapa yang boleh membukanya tidak diputuskan di sini. `AppAccessMiddleware`
mencocokkan `app_name` rute ini ke modul sebuah role, dan karena ``audit``
tidak disebut di role mana pun, yang lolos cuma `superadmin` -- satu-satunya
role yang punya ``'*'``. Itu bawaan yang benar untuk log ini: isinya perbuatan
orang lain.

## Classes

| Class | Description |
| :--- | :--- |
| [LogRow](classes/LogRow/index.md) | Satu baris log yang sudah siap dicetak. |

## Functions

| Function | Description |
| :--- | :--- |
| [log](functions/log.md) | Halaman audit log. |
| [log_entries](functions/log_entries.md) | Every row of the log, newest first. |
| [log_rows](functions/log_rows.md) | Region tabelnya saja, diambil halamannya lewat htmx saat nomor halaman diklik. |
| [log_table_spec](functions/log_table_spec.md) | Deklarasi tabel audit log. |
| [may_read_log](functions/may_read_log.md) | Whether `user` may read what other people did: whoever may open the audit module, which no role names, so the one who holds `*` and whoever has been given it by grant. |
| [newest_first](functions/newest_first.md) | `entries`, newest first, with what a page prints of each read in the same query: without `select_related` a page of 25 rows pays 51 queries. |
| [prepare_row](functions/prepare_row.md) | Satu `LogEntry` jadi satu :class:`LogRow`. |
| [recent_rows](functions/recent_rows.md) | The newest `limit` rows as `LogRow`s, of everyone or of `actor` alone. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACTION_SLUG](attributes/ACTION_SLUG.md) | Pemetaan konstanta LogEntry.Action ke nama slug kelas CSS badge (create, update, delete, access). |
| [NOTE_LABELS](attributes/NOTE_LABELS.md) | Pemetaan kunci pada LogEntry.additional_data ke label tampilan catatan tambahan di samping baris log. |
| [RECENT_LIMIT](attributes/RECENT_LIMIT.md) | Batas bawaan jumlah baris terbaru (25) yang dikembalikan oleh fungsi recent_rows. |
