# secretary.models

Mendefinisikan model ChatSession dan Exchange untuk mencatat sesi percakapan serta riwayat tanya-jawab Secretary di portal modul maupun WhatsApp.

## Definition

- **Type:** Module
- **Module:** Secretary
- **Namespace:** `secretary.models`

## Classes

| Class | Description |
| :--- | :--- |
| [ChatSession](classes/ChatSession/index.md) | One conversation: what one person asked in one module through one channel (the module's portal, or one WhatsApp group or private chat with the Cockpit Agent number), from the first question until they start a new chat or pause longer than `sessions.GAP`. |
| [Exchange](classes/Exchange/index.md) | One question asked of the Secretary and what it answered. Append-only. |
