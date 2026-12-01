# Attributes (CashFlowEntrySource)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [entry](entry.md) | - | ForeignKey (`CASCADE`) ke `CashFlowEntry` yang ditandai asalnya oleh penanda sumber ini. |
| [objects](objects.md) | - | Manager default `CashFlowEntrySource` berbasis `GuardedQuerySet`. |
| [revenue_center_basis](revenue_center_basis.md) | - | CharField opsional penanda aturan penentuan revenue center yang terakhir dipakai ETL. |
| [source_id](source_id.md) | - | BigIntegerField primary key baris pada tabel sumber eksternal. |
| [source_table](source_table.md) | - | CharField nama tabel asal pada sistem sumber eksternal. |
| [split_count](split_count.md) | - | How many entries this source row was split into: its markers under the same table and id. |
| [split_index](split_index.md) | - | PositiveSmallIntegerField indeks pecahan entri dari satu baris sumber (default `0`). |
| [synced_at](synced_at.md) | - | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir penanda sumber. |
