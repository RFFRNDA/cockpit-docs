# wa_known

`{"known": bool, "account": bool, "named": bool}`, asked by Agent Monitoring's `secretary_wa` before it routes.

## Definition

- **Type:** Function
- **Namespace:** `secretary.views`

```python
def wa_known(request)
```

## Remarks

`known`: an intake open in the body (Agent Monitoring's switches, as for `wa_ask`) would post what `sender`
writes; with it the sender may be asked which app they mean. `account`: the sender has an account, so the
Secretary answers their plain text and Agent Monitoring keeps it here instead of giving it to another app.`named`: `text` (optional) is a "#..." message naming a project of an intake here, whatever its switch or the
sender's right, so a person with an account in another app too is sent to the app whose project the tag names;
the switch or the refusal then answers it here, not a post in the other app.
Someone without an account is never known: intakes post for accounts only, never for a group guest. A POST
like `wa_ask`: a phone number in a URL lands in the access logs.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
