# AlertEvent

Append-only trail of an alert: detection, then each reviewer decision.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class AlertEvent
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actor](attributes/actor.md) | ForeignKey opsional (`PROTECT`) ke model user pengambil keputusan (null untuk event deteksi oleh scan). |
| [alert](attributes/alert.md) | ForeignKey (`CASCADE`) ke `Alert` yang riwayat statusnya dicatat oleh event ini. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu pencatatan event atau keputusan peninjau. |
| [note](attributes/note.md) | TextField opsional alasan keputusan (wajib terisi untuk setiap keputusan manusia). |
| [status](attributes/status.md) | CharField pilihan `Status` yang ditetapkan oleh event ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menolak penyimpanan ulang baris `AlertEvent` yang sudah ada (`ValidationError`) agar riwayat bersifat append-only. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan kronologis (`created_at`, `pk`) dan check constraint bahwa event ber-actor wajib memiliki `note`. |
