# secretary

## `secretary.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ChatSession` | One conversation: what one person asked in one module through one channel (the module's portal, |
| `Exchange` | One question asked of the Secretary and what it answered. Append-only. |

### `class secretary.models.ChatSession`

```python
class ChatSession
```

**Bases:** `models.Model`

One conversation: what one person asked in one module through one channel (the module's portal,
or one WhatsApp group or private chat with the Cockpit Agent number), from the first question until
they start a new chat or pause longer than `sessions.GAP`.

Its start and its last question are its exchanges' times, not columns of its own. A session is
deleted with its exchanges `sessions.RETENTION_DAYS` after its last question (`sessions.prune`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CHANNELS` | - | - |
| `channel` | - | - |
| `chat_id` | - | - |
| `chat_name` | - | - |
| `created_at` | - | - |
| `ended_at` | - | - |
| `guest` | - | - |
| `module` | - | - |
| `user` | - | - |

### `class secretary.models.Exchange`

```python
class Exchange
```

**Bases:** `models.Model`

One question asked of the Secretary and what it answered. Append-only.

A reply to the last answer's closed question (a yes to its offer, the project or material it asked for)
is read with the session's earlier rows (`pipeline._awaited`, `pipeline.history`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CHAT` | - | - |
| `LLM` | - | - |
| `LLM_REJECTED` | - | - |
| `LLM_UNAVAILABLE` | - | - |
| `NOT_FOUND` | - | - |
| `REFUSED` | - | - |
| `ROUTES` | - | - |
| `TEMPLATE` | - | - |
| `UNCLEAR` | - | - |
| `answer` | - | - |
| `asked_on` | - | - |
| `created_at` | - | - |
| `flags` | - | - |
| `intent` | - | - |
| `llm_calls` | - | - |
| `llm_ms` | - | - |
| `llm_provider` | - | - |
| `offer` | - | - |
| `project_code` | - | - |
| `question` | - | - |
| `route` | - | - |
| `session` | - | - |
| `sources` | - | - |
| `total_ms` | - | - |

## `secretary.views`

Two doors: a module's portal asks, and Agent Monitoring reads the log.

`ask`, `history` and `new_chat` are mounted inside each module's own URLconf
(`urls_doors.py`, included by `pinishi/urls.py`), so the module gate in
`AppAccessMiddleware` stands in front of them like any page of that module. The
`session*` feeds are read by Agent Monitoring over `AGENT2_FEED_TOKEN`.

Mounted with `module=None` (the executive agents' page, `executive/urls.py`), the
three doors are the Corporate Secretary's: it picks the module secretary as it
does on WhatsApp (`corporate.pick`), and the pipeline still asks for that
module's view right.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `ask` | - |
| `history` | The asker's running session in this module, so the panel picks up where it was left. |
| `llm_calls` | `?after=<exchange id>`: every LLM call of the exchanges after it, oldest first, with real token counts. |
| `new_chat` | End the running conversation: the next question starts a session with no earlier turns. |
| `session_detail` | One session in full: every question, every answer, and how each was produced. |
| `session_list` | The latest sessions, and the week's counts by route. |
| `switches` | The Corsec Agent and its module secretaries, each switched on or off, for Agent Monitoring's switches. |
| `wa_ask` | One WhatsApp message to the Cockpit Agent number, relayed by Agent Monitoring; the reply to send back. |
| `wa_known` | `{"known": bool, "account": bool, "named": bool}`, asked by Agent Monitoring's `secretary_wa` before it routes. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `FEED_SESSIONS` | - | - |
| `FEED_VERSION` | - | - |
| `LLM_CALLS_PAGE` | - | - |
| `PREVIEW` | - | - |
| `logger` | - | - |

### `secretary.views.ask`

```python
def secretary.views.ask(request, module)
```

### `secretary.views.history`

```python
def secretary.views.history(request, module)
```

The asker's running session in this module, so the panel picks up where it was left.

### `secretary.views.llm_calls`

```python
def secretary.views.llm_calls(request)
```

`?after=<exchange id>`: every LLM call of the exchanges after it, oldest first, with real token counts.

Each call has a stable `id` (`secretary:<exchange>:<n>`), so a page read twice is not counted twice.
`last` is the last exchange read, whether or not it called an LLM, so the reader moves past it.

### `secretary.views.new_chat`

```python
def secretary.views.new_chat(request, module)
```

End the running conversation: the next question starts a session with no earlier turns.

### `secretary.views.session_detail`

```python
def secretary.views.session_detail(request, pk)
```

One session in full: every question, every answer, and how each was produced.

### `secretary.views.session_list`

```python
def secretary.views.session_list(request)
```

The latest sessions, and the week's counts by route.

### `secretary.views.switches`

```python
def secretary.views.switches(request)
```

The Corsec Agent and its module secretaries, each switched on or off, for Agent Monitoring's switches.

GET lists them, `module` '' first being the Corsec Agent itself; POST `{"module", "enabled"}` switches one, on the same
row Access Control's features page writes (`custom_auth.features`), and answers the list. A question for one
switched off is refused (`pipeline.INACTIVE`).

### `secretary.views.wa_ask`

```python
def secretary.views.wa_ask(request)
```

One WhatsApp message to the Cockpit Agent number, relayed by Agent Monitoring; the reply to send back.

Body: `sender` (the asker's number, `62...`) and `sender_name` (their WhatsApp name), `text` (the mention
already taken out), `chat` (group or private JID), `group`, `chat_name`, `quoted` and `quoted_from_agent`
for a reply. For the intakes (the Diskusi and Document Agents) also `message_id`, `quoted_id` and `quoted_key`
(the replied-to message and its key in Agent Monitoring's send log), `media`, `discussion` and `documents` (their
switches there) and `public_url`; a file comes as multipart, the same body in a `payload` field beside `file`.
The reply is `corporate.answer`'s: `answer`, `react`, `sources`, and `asks` when it waits for the sender's reply.
CSRF-exempt because the caller is a server holding the feed token, not a browser with a session.

### `secretary.views.wa_known`

```python
def secretary.views.wa_known(request)
```

`{"known": bool, "account": bool, "named": bool}`, asked by Agent Monitoring's `secretary_wa` before it routes.

`known`: an intake open in the body (Agent Monitoring's switches, as for `wa_ask`) would post what `sender`
writes; with it the sender may be asked which app they mean. `account`: the sender has an account, so the
Secretary answers their plain text and Agent Monitoring keeps it here instead of giving it to another app.
`named`: `text` (optional) is a "#..." message naming a project of an intake here, whatever its switch or the
sender's right, so a person with an account in another app too is sent to the app whose project the tag names;
the switch or the refusal then answers it here, not a post in the other app.
Someone without an account is never known: intakes post for accounts only, never for a group guest. A POST
like `wa_ask`: a phone number in a URL lands in the access logs.
