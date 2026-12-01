# CashFlowImportRow

The import file row a `CashFlowEntry` was made from: the identity `import_cashflow` matches on.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CashFlowImportRow
```

## Remarks

A treasury file row has no id, so its identity is its columns (`row_key`, see`cashflow_duplicates.import_row_key`) and how many identical rows came before it in the same file
(`occurrence`). A file imported again finds every row here and adds nothing; two identical lines in
one file are two transactions and both land. The unique pair makes the database refuse a second
import of the same row, also when two imports run at once.

Separate from `CashFlowEntrySource`: a marker there means the ETL owns the entry and may rewrite or
prune it, which an imported row never is. The key records what was imported, so an entry edited on
its page afterwards is still recognized when the same file comes again.

DEBT: two files that each hold one line identical in every column read as one transaction, and the
second line is skipped; both land only when they sit in one file. A source id column in the import
format would remove it.
DEBT: an entry typed on its page gets no row here, so a file line identical to it lands beside it.
Entries that existed before this table were all given one (migration 0033), typed or imported.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [entry](attributes/entry.md) | OneToOneField (`CASCADE`) ke `CashFlowEntry` yang dibuat dari baris berkas impor ini. |
| [occurrence](attributes/occurrence.md) | PositiveIntegerField nomor urut kemunculan baris identik di dalam satu berkas impor. |
| [row_key](attributes/row_key.md) | CharField kunci hash kolom baris berkas impor untuk mencegah impor duplikat. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `row_key` dan `occurrence`. |
