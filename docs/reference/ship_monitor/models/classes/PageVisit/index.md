# PageVisit

How often one person opened one page on one day: what the "Quick Access" band ranks.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.models`
- **Bases:** `models.Model`

```python
class PageVisit
```

## Remarks

One row per day rather than a running total, so the ranking reads a window (`pagevisit.VISIT_WINDOW_DAYS`) and
days past it can be deleted. `path` carries the object a page shows (`/account-payable/entries/12/`), never the
query string. `title` is the page's own `<title>` at the last visit, a label only.

Not registered in the admin: it is one person's browsing record, read only by the band on their own landing.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [count](attributes/count.md) | - |
| [day](attributes/day.md) | - |
| [path](attributes/path.md) | - |
| [title](attributes/title.md) | - |
| [user](attributes/user.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
