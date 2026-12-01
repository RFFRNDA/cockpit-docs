# telegram_webhook

Endpoint webhook POST bebas CSRF yang menerima payload JSON Telegram dan memanggil `handle_telegram_update` dengan menyerap error agar selalu mengembalikan status 200.

## Definition

- **Type:** Function
- **Namespace:** `localization.views`

```python
def telegram_webhook(request)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
