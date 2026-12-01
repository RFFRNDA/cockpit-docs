# invoice_detail

One document: its figures, its terms and what settled them, its flags and its follow-ups.

## Definition

- **Type:** Function
- **Namespace:** `account_receivable.views`

```python
def invoice_detail(request, pk, **extra)
```

## Remarks

`extra` carries a form that came back with errors, so the page shows it as it was typed.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
| `extra` | - | `{}` |
