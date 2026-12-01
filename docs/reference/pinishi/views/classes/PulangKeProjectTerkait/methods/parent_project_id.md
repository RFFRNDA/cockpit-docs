# parent_project_id

Project of the parent record an Add link prefilled (`?purchasing_plan_id=`, ...).

## Definition

- **Type:** Method
- **Namespace:** `pinishi.views`
- **Class:** `PulangKeProjectTerkait`

```python
def parent_project_id()
```

## Remarks

Add links under a batch or an activity name that parent, not the project.
Without this, Batal fell back to the module landing, which opens the
first project instead of the one the user was in.
