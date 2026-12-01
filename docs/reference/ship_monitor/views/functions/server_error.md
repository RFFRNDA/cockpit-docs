# server_error

The 500 page, carrying the request id and nothing else about the fault.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.views`

```python
def server_error(request, template_name='500.html')
```

## Remarks

Django's own handler renders the template with no context at all, so the
page has no way to name the failure it belongs to. That leaves a reporter
with a screenshot that matches every other 500 ever served, and the person
reading the journal with no way to tell which traceback is the one.

Rendered without the request on purpose: context processors run queries and
touch the session, and this view is reached precisely when something in
that direction has already broken.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `template_name` | - | `'500.html'` |
