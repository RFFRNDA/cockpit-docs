# AlertRecord

One source row behind an alert, with the values the rule read from it then.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class AlertRecord
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [alert](attributes/alert.md) | ForeignKey (`CASCADE`) ke `Alert` yang didukung oleh baris bukti sumber ini. |
| [record_id](attributes/record_id.md) | CharField ID baris sumber bukti dalam bentuk string. |
| [snapshot](attributes/snapshot.md) | JSONField salinan nilai kolom baris sumber sebagaimana diamati saat deteksi. |
| [source](attributes/source.md) | CharField label model atau tabel asal baris bukti (misalnya `'account_payable.APEntry'`). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint agar satu `(source, record_id)` tersimpan sekali per `alert`. |
