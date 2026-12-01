# ReturnToTimeline

Save and Cancel both return to the Timeline tab.

## Definition

- **Type:** Class
- **Namespace:** `finance.views`

```python
class ReturnToTimeline
```

## Remarks

Without `cancel_url` the Cancel button falls back to the page's default tab;
the rule is md_files/design/13-tujuan-sesudah-simpan.md §6.

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menetapkan default `cancel_url` pada konteks template ke `get_success_url()`. |
| [get_success_url](methods/get_success_url.md) | Mengembalikan URL rute `finance:cash_flow_timeline`. |
