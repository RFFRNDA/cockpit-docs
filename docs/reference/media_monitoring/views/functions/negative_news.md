# negative_news

{state, kind, items} from the `_news_params` read: state is 'ready', 'empty' or 'unavailable' (also when agent_news is not configured). The PDF passes None to keep each summary whole.

## Definition

- **Type:** Function
- **Namespace:** `media_monitoring.views`

```python
def negative_news(answer, summary_chars: int | None = SUMMARY_CHARS) -> dict
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `answer` | - | - |
| `summary_chars` | `int \| None` | `SUMMARY_CHARS` |
