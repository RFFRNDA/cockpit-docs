# throughput

Finished work over the period, as bars: [{'label', 'employees', 'interns', 'estimated'}].

## Definition

- **Type:** Function
- **Namespace:** `agile.taskreport.services`

```python
def throughput(start, end, work=None, source=KANBAN, interns=None)
```

## Remarks

A finished item is an intern's when its person is one; work with no person counts with the employees here, though no
card of a person lists it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `start` | - | - |
| `end` | - | - |
| `work` | - | `None` |
| `source` | - | `KANBAN` |
| `interns` | - | `None` |
