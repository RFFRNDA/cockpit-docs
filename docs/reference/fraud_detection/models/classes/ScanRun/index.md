# ScanRun

One run of every active rule: when, and how many matches and new alerts.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.Model`

```python
class ScanRun
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created](attributes/created.md) | PositiveIntegerField jumlah alert baru yang dibuat selama satu kali pemindaian. |
| [finished_at](attributes/finished_at.md) | DateTimeField opsional waktu selesainya pemindaian. |
| [matched](attributes/matched.md) | PositiveIntegerField jumlah total temuan yang cocok selama satu kali pemindaian. |
| [started_at](attributes/started_at.md) | DateTimeField (`auto_now_add=True`) waktu dimulainya pemindaian. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi urutan terbaru dulu berdasarkan `-started_at`. |
