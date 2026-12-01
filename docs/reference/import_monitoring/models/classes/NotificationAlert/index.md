# NotificationAlert

Notification event logs (Module 8).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class NotificationAlert
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [app](attributes/app.md) | Nama modul atau sub-fitur sumber pemicu notifikasi. |
| [channel](attributes/channel.md) | Kanal pengiriman notifikasi seperti Email Queue atau WhatsApp Queue. |
| [remarks](attributes/remarks.md) | Isi pesan atau keterangan peristiwa pada log notifikasi. |
| [status](attributes/status.md) | Status antrean pengiriman notifikasi dengan bawaan `'QUEUED'`. |
| [time](attributes/time.md) | Waktu kejadian notifikasi dalam format string `'HH:MM'`. |
