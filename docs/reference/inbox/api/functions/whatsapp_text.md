# whatsapp_text

The text of the notice `row` for a phone: title, message, and the page link.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def whatsapp_text(row)
```

## Remarks

The link needs `COCKPIT_PUBLIC_URL`; without it the text goes without the link, which still tells the person
that something waits for them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `row` | - | - |
