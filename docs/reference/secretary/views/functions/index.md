# Functions (secretary.views)

| Function | Description |
| :--- | :--- |
| [ask](ask.md) | Menerima payload JSON pertanyaan dari portal modul maupun Executive, memvalidasi inputnya, meneruskannya ke pipeline.answer, dan mengembalikan balasan JSON. |
| [history](history.md) | The asker's running session in this module, so the panel picks up where it was left. |
| [llm_calls](llm_calls.md) | `?after=<exchange id>`: every LLM call of the exchanges after it, oldest first, with real token counts. |
| [new_chat](new_chat.md) | End the running conversation: the next question starts a session with no earlier turns. |
| [session_detail](session_detail.md) | One session in full: every question, every answer, and how each was produced. |
| [session_list](session_list.md) | The latest sessions, and the week's counts by route. |
| [switches](switches.md) | The Corsec Agent and its module secretaries, each switched on or off, for Agent Monitoring's switches. |
| [wa_ask](wa_ask.md) | One WhatsApp message to the Cockpit Agent number, relayed by Agent Monitoring; the reply to send back. |
| [wa_known](wa_known.md) | `{"known": bool, "account": bool, "named": bool}`, asked by Agent Monitoring's `secretary_wa` before it routes. |
