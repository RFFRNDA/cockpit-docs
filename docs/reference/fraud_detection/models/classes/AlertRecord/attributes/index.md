# Attributes (AlertRecord)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [alert](alert.md) | - | ForeignKey (`CASCADE`) ke `Alert` yang didukung oleh baris bukti sumber ini. |
| [record_id](record_id.md) | - | CharField ID baris sumber bukti dalam bentuk string. |
| [snapshot](snapshot.md) | - | JSONField salinan nilai kolom baris sumber sebagaimana diamati saat deteksi. |
| [source](source.md) | - | CharField label model atau tabel asal baris bukti (misalnya `'account_payable.APEntry'`). |
