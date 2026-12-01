# secretary.views

Two doors: a module's portal asks, and Agent Monitoring reads the log.

## Definition

- **Type:** Module
- **Module:** Secretary
- **Namespace:** `secretary.views`

## Remarks

`ask`, `history` and `new_chat` are mounted inside each module's own URLconf
(`urls_doors.py`, included by `pinishi/urls.py`), so the module gate in`AppAccessMiddleware` stands in front of them like any page of that module. The`session*` feeds are read by Agent Monitoring over `AGENT2_FEED_TOKEN`.

Mounted with `module=None` (the executive agents' page, `executive/urls.py`), the
three doors are the Corporate Secretary's: it picks the module secretary as it
does on WhatsApp (`corporate.pick`), and the pipeline still asks for that
module's view right.

## Functions

| Function | Description |
| :--- | :--- |
| [ask](functions/ask.md) | Menerima payload JSON pertanyaan dari portal modul maupun Executive, memvalidasi inputnya, meneruskannya ke pipeline.answer, dan mengembalikan balasan JSON. |
| [history](functions/history.md) | The asker's running session in this module, so the panel picks up where it was left. |
| [llm_calls](functions/llm_calls.md) | `?after=<exchange id>`: every LLM call of the exchanges after it, oldest first, with real token counts. |
| [new_chat](functions/new_chat.md) | End the running conversation: the next question starts a session with no earlier turns. |
| [session_detail](functions/session_detail.md) | One session in full: every question, every answer, and how each was produced. |
| [session_list](functions/session_list.md) | The latest sessions, and the week's counts by route. |
| [switches](functions/switches.md) | The Corsec Agent and its module secretaries, each switched on or off, for Agent Monitoring's switches. |
| [wa_ask](functions/wa_ask.md) | One WhatsApp message to the Cockpit Agent number, relayed by Agent Monitoring; the reply to send back. |
| [wa_known](functions/wa_known.md) | `{"known": bool, "account": bool, "named": bool}`, asked by Agent Monitoring's `secretary_wa` before it routes. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [FEED_SESSIONS](attributes/FEED_SESSIONS.md) | Jumlah maksimum sesi percakapan terbaru yang dikembalikan oleh endpoint session_list. |
| [FEED_VERSION](attributes/FEED_VERSION.md) | Versi skema JSON feed Secretary yang dikirimkan ke Agent Monitoring. |
| [LLM_CALLS_PAGE](attributes/LLM_CALLS_PAGE.md) | Batas jumlah baris Exchange per halaman pada endpoint paginasi llm_calls. |
| [logger](attributes/logger.md) | Logger modul untuk mencatat kegagalan pemrosesan permintaan Secretary di portal dan WhatsApp. |
| [PREVIEW](attributes/PREVIEW.md) | Batas panjang karakter pratinjau pertanyaan terakhir pada ringkasan sesi. |
