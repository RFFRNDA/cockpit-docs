# FollowUp

One entry in the log of collecting a document: a contact with the customer and what they promised, or an internal note, which may move the document to another stage without anyone being contacted.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class FollowUp
```

## Remarks

Tied to the ERP document by its id rather than to the local row: the sync deletes and remakes a document's row
when ERP sends it back to draft and posts it again, and the record of who was called and what was promised must
survive that. A follow-up whose document is gone from ERP stays, and shows again if the document comes back.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [assignee](attributes/assignee.md) | ForeignKey opsional (`SET_NULL`) ke model user pelaksana tindak lanjut berikutnya. |
| [author](attributes/author.md) | ForeignKey (`PROTECT`) ke model user pencatat entri tindak lanjut ini. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu pembuatan entri tindak lanjut. |
| [happened_on](attributes/happened_on.md) | DateField tanggal dilakukannya kontak pelanggan atau pencatatan catatan internal. |
| [invoice](attributes/invoice.md) | ForeignKey (`DO_NOTHING`, `db_constraint=False`) ke `Invoice` melalui `move_id` ERP. |
| [kind](attributes/kind.md) | CharField pilihan `FollowUp.Kind` antara kontak pelanggan atau catatan internal (default `contact`). |
| [next_action_on](attributes/next_action_on.md) | DateField opsional tanggal rencana tindak lanjut berikutnya terhadap dokumen. |
| [note](attributes/note.md) | TextField catatan rincian komunikasi penagihan atau keterangan internal. |
| [objects](attributes/objects.md) | Manager default `FollowUp` berbasis `GuardedQuerySet`. |
| [promised_amount](attributes/promised_amount.md) | DecimalField opsional nominal pembayaran yang dijanjikan oleh pelanggan. |
| [promised_on](attributes/promised_on.md) | DateField opsional tanggal pembayaran yang dijanjikan oleh pelanggan. |
| [stage](attributes/stage.md) | CharField pilihan `FollowUp.Stage` yang menunjukkan tahapan penagihan yang dicapai. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Kind` | Kelas `TextChoices` jenis entri tindak lanjut penagihan (`CONTACT`, `NOTE`). |
| `Meta` | Konfigurasi urutan terbaru dulu berdasarkan `-happened_on` dan `-created_at`. |
| `Stage` | How far collecting a document got with this entry, in the order collection usually goes. |
