# llm_calls

`?after=<exchange id>`: every LLM call of the exchanges after it, oldest first, with real token counts.

## Definition

- **Type:** Function
- **Namespace:** `secretary.views`

```python
def llm_calls(request)
```

## Remarks

Each call has a stable `id` (`secretary:<exchange>:<n>`), so a page read twice is not counted twice.`last` is the last exchange read, whether or not it called an LLM, so the reader moves past it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
