# wa_ask

One WhatsApp message to the Cockpit Agent number, relayed by Agent Monitoring; the reply to send back.

## Definition

- **Type:** Function
- **Namespace:** `secretary.views`

```python
def wa_ask(request)
```

## Remarks

Body: `sender` (the asker's number, `62...`) and `sender_name` (their WhatsApp name), `text` (the mention
already taken out), `chat` (group or private JID), `group`, `chat_name`, `quoted` and `quoted_from_agent`
for a reply. For the intakes (the Diskusi and Document Agents) also `message_id`, `quoted_id` and `quoted_key`
(the replied-to message and its key in Agent Monitoring's send log), `media`, `discussion` and `documents` (their
switches there) and `public_url`; a file comes as multipart, the same body in a `payload` field beside `file`.
The reply is `corporate.answer`'s: `answer`, `react`, `sources`, and `asks` when it waits for the sender's reply.
CSRF-exempt because the caller is a server holding the feed token, not a browser with a session.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
