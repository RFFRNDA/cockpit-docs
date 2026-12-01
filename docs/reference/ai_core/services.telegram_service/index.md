# ai_core.services.telegram_service

Telegram notification helpers, shared across every app's AI agent.

## Definition

- **Type:** Module
- **Module:** AI Core
- **Namespace:** `ai_core.services.telegram_service`

## Remarks

Moved from `localization/services/telegram_service.py` -- the implementation
was already app-agnostic (it reads `report.project`, `report.warnings_data`,`report.created_at` via plain attribute access, and `project.telegram_chat_id`
via `getattr()` with a fallback to `settings.TELEGRAM_CHAT_ID`), so no
behavior change was needed to make it reusable. Any app's `signals.py` can
import from here instead of reaching into `localization`.

## Functions

| Function | Description |
| :--- | :--- |
| [format_risk_summary](functions/format_risk_summary.md) | Reads report.warnings_data, maps type to sort weight, sorts descending, and builds HTML-formatted messages. Splits into multiple messages if exceeds 4096 chars. |
| [format_supervisor_summary](functions/format_supervisor_summary.md) | Formats SupervisorReport into Telegram messages. |
| [resolve_chat_id](functions/resolve_chat_id.md) | Returns project.telegram_chat_id if set, otherwise settings.TELEGRAM_CHAT_ID. |
| [send_custom_telegram_message](functions/send_custom_telegram_message.md) | Mengirim pesan HTML kustom ke chat_id tertentu melalui send_raw_telegram_api dengan metode sendMessage. |
| [send_raw_telegram_api](functions/send_raw_telegram_api.md) | Memanggil endpoint Telegram Bot API secara langsung via HTTP POST dengan melewati eksekusi saat pengujian atau ketika token belum dikonfigurasi. |
| [send_telegram_message](functions/send_telegram_message.md) | Sends a single Telegram message to the specified chat ID. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [logger](attributes/logger.md) | Logger modul untuk mencatat kegagalan pemanggilan Telegram Bot API. |
