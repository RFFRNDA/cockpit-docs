# Functions (ai_core.services.telegram_service)

| Function | Description |
| :--- | :--- |
| [format_risk_summary](format_risk_summary.md) | Reads report.warnings_data, maps type to sort weight, sorts descending, and builds HTML-formatted messages. Splits into multiple messages if exceeds 4096 chars. |
| [format_supervisor_summary](format_supervisor_summary.md) | Formats SupervisorReport into Telegram messages. |
| [resolve_chat_id](resolve_chat_id.md) | Returns project.telegram_chat_id if set, otherwise settings.TELEGRAM_CHAT_ID. |
| [send_custom_telegram_message](send_custom_telegram_message.md) | - |
| [send_raw_telegram_api](send_raw_telegram_api.md) | - |
| [send_telegram_message](send_telegram_message.md) | Sends a single Telegram message to the specified chat ID. |
