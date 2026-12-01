# nav_answer

The answer card for `q` (`ship_monitor/intent.py` `answer_card`), as HTML to put under the intent bar.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.views`

```python
def nav_answer(request)
```

## Remarks

`project` is the project the person picked from the card's choices. A sentence no Secretary the person may read
answers gets a 404, so the bar falls back to the pages.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
