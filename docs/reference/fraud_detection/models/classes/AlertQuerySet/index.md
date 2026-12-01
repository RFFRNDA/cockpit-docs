# AlertQuerySet

QuerySet khusus `Alert` untuk menganotasi `status` terkini berdasarkan `AlertEvent` paling akhir.

## Definition

- **Type:** Class
- **Namespace:** `fraud_detection.models`
- **Bases:** `models.QuerySet`

```python
class AlertQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [with_status](methods/with_status.md) | Annotate `status`: the latest event's, so the trail is the only place it is written. |
