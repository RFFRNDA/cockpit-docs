# clean

The task, plan and route must belong to this requirement's project and component.

## Definition

- **Type:** Method
- **Namespace:** `scm.models`
- **Class:** `SCMProjectRequirement`

```python
def clean()
```

## Remarks

Rules across one row's own foreign keys, so they live here rather than
in a database constraint that cannot reach the other tables.
