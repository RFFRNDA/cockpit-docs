# CashFlowEntrySource

Asal satu `CashFlowEntry` di sistem luar, untuk ETL yang dijalankan berulang.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CashFlowEntrySource
```

## Remarks

Tanpa penanda ini, rerun ETL tidak punya cara membedakan baris yang ia buat
sendiri dari baris yang diisi manusia -- dan keduanya memang hidup
berdampingan, karena sebagian arus kas belum ada di ERP dan tetap diisi lewat`import_cashflow`. Menghapus-lalu-isi-ulang berdasarkan rentang tanggal akan
ikut menyapu baris manual itu tanpa jejak.

Satu tabel untuk semua tabel sumber, bukan satu tabel per sumber: yang
membedakan asal cukup kolom `source_table`. Itu unit skala yang benar untuk
database sumber yang punya ribuan tabel.

Baris `CashFlowEntry` **tanpa** baris di sini adalah baris milik manusia.
ETL tidak boleh menyentuhnya, dan itulah pertanyaan yang tidak bisa dijawab
oleh `update_or_create` saja.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [entry](attributes/entry.md) | - |
| [objects](attributes/objects.md) | - |
| [revenue_center_basis](attributes/revenue_center_basis.md) | - |
| [source_id](attributes/source_id.md) | - |
| [source_table](attributes/source_table.md) | - |
| [split_count](attributes/split_count.md) | How many entries this source row was split into: its markers under the same table and id. |
| [split_index](attributes/split_index.md) | - |
| [synced_at](attributes/synced_at.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
