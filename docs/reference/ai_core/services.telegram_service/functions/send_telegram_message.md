# send_telegram_message

Sends a single Telegram message to the specified chat ID.

## Definition

- **Type:** Function
- **Namespace:** `ai_core.services.telegram_service`

```python
def send_telegram_message(chat_id: str, text: str) -> Optional[requests.Response]
```

## Remarks

Every AI-report model's post_save signal calls this synchronously
(account_payable, localization, marketing, pinishi), so any`manage.py test` run that saves one of those models would otherwise block
~30s per save waiting on a real `requests.post()`. No-op during tests
(see ship_monitor.testconfig.running_tests), regardless of whether a
token happens to be configured.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `chat_id` | `str` | - |
| `text` | `str` | - |
