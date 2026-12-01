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
| [entry](attributes/entry.md) | ForeignKey (`CASCADE`) ke `CashFlowEntry` yang ditandai asalnya oleh penanda sumber ini. |
| [objects](attributes/objects.md) | Manager default `CashFlowEntrySource` berbasis `GuardedQuerySet`. |
| [revenue_center_basis](attributes/revenue_center_basis.md) | CharField opsional penanda aturan penentuan revenue center yang terakhir dipakai ETL. |
| [source_id](attributes/source_id.md) | BigIntegerField primary key baris pada tabel sumber eksternal. |
| [source_table](attributes/source_table.md) | CharField nama tabel asal pada sistem sumber eksternal. |
| [split_count](attributes/split_count.md) | How many entries this source row was split into: its markers under the same table and id. |
| [split_index](attributes/split_index.md) | PositiveSmallIntegerField indeks pecahan entri dari satu baris sumber (default `0`). |
| [synced_at](attributes/synced_at.md) | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir penanda sumber. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada kombinasi `source_table`, `source_id`, dan `split_index`. |
