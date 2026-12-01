# switches

The Corsec Agent and its module secretaries, each switched on or off, for Agent Monitoring's switches.

## Definition

- **Type:** Function
- **Namespace:** `secretary.views`

```python
def switches(request)
```

## Remarks

GET lists them, `module` '' first being the Corsec Agent itself; POST `{"module", "enabled"}` switches one, on the same
row Access Control's features page writes (`custom_auth.features`), and answers the list. A question for one
switched off is refused (`pipeline.INACTIVE`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
