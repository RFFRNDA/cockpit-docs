# SettingChange

Append-only trail of every change to a rule's settings or to the sensitive accounts.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class SettingChange
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actor](attributes/actor.md) | ForeignKey (`PROTECT`) ke model user yang mengubah pengaturan aturan atau daftar akun sensitif. |
| [after](attributes/after.md) | CharField opsional nilai pengaturan atau status sensitivitas sesudah perubahan. |
| [before](attributes/before.md) | CharField opsional nilai pengaturan atau status sensitivitas sebelum perubahan. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu pencatatan perubahan pengaturan. |
| [note](attributes/note.md) | TextField opsional catatan alasan perubahan pengaturan. |
| [rule_key](attributes/rule_key.md) | CharField terindeks kunci aturan deteksi yang pengaturannya diubah. |
| [subject](attributes/subject.md) | CharField nama parameter aturan atau akun yang mengalami perubahan. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menolak penyimpanan ulang baris `SettingChange` yang sudah ada (`ValidationError`) agar riwayat bersifat append-only. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan terbaru dulu berdasarkan `-created_at` dan `-pk`. |
