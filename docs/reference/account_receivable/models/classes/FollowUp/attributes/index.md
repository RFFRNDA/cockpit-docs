# Attributes (FollowUp)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [assignee](assignee.md) | - | ForeignKey opsional (`SET_NULL`) ke model user pelaksana tindak lanjut berikutnya. |
| [author](author.md) | - | ForeignKey (`PROTECT`) ke model user pencatat entri tindak lanjut ini. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pembuatan entri tindak lanjut. |
| [happened_on](happened_on.md) | - | DateField tanggal dilakukannya kontak pelanggan atau pencatatan catatan internal. |
| [invoice](invoice.md) | - | ForeignKey (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [kind](kind.md) | - | CharField pilihan `FollowUp.Kind` antara kontak pelanggan atau catatan internal (default `contact`). |
| [next_action_on](next_action_on.md) | - | DateField opsional tanggal rencana tindak lanjut berikutnya terhadap dokumen. |
| [note](note.md) | - | TextField catatan rincian komunikasi penagihan atau keterangan internal. |
| [objects](objects.md) | - | Manager default `FollowUp` berbasis `GuardedQuerySet`. |
| [promised_amount](promised_amount.md) | - | DecimalField opsional nominal pembayaran yang dijanjikan oleh pelanggan. |
| [promised_on](promised_on.md) | - | DateField opsional tanggal pembayaran yang dijanjikan oleh pelanggan. |
| [stage](stage.md) | - | CharField pilihan `FollowUp.Stage` yang menunjukkan tahapan penagihan yang dicapai. |
