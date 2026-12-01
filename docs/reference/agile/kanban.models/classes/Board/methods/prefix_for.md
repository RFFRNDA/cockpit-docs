# prefix_for

The prefix a project name suggests: the initials of its words, or the first three letters of one word.

## Definition

- **Type:** Method
- **Namespace:** `agile.kanban.models`
- **Class:** `Board`

```python
def prefix_for(name, exclude_pk=None, fallback='')
```

## Remarks

A prefix another project holds gets a number after it. A name with fewer than two letters makes `fallback`, which
is '' unless the caller needs a prefix anyway.

ponytail: two projects made at the same moment can pick the same prefix, and one of them gets an error page. A
retry on the unique constraint would remove it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | - | - |
| `exclude_pk` | - | `None` |
| `fallback` | - | `''` |
