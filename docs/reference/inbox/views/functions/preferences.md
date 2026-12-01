# preferences

The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp.

## Definition

- **Type:** Function
- **Namespace:** `inbox.views`

```python
def preferences(request)
```

## Remarks

Anyone signed in has it and touches only their own rows. Every kind is listed to everyone: who receives a kind
is decided by the sender's own rules, and a person who is texted must always find the box to stop it. The number
itself is not edited here: it is how the Secretary knows who is writing, and a number anyone may type could be
somebody else's.

A save sent with `fetch` is answered in place (`answer_in_place`); a plain POST is redirected back here.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
