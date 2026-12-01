# project_detail

One project read in three groups: where the money it used came from, what it received, and where its money went.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def project_detail(request, pk=None)
```

## Remarks

The figures are the project's column and row of the project flow (`project_flow_summary`),
for the period the flow was opened with; each group's table lists the entries behind its figure
and they add up to it (`PROJECT_LOG_SIDES`). The figures of "Funded by" and "Used", and the rows
of their breakdowns, narrow their table to the entries they add up (`OtherProject`).

Without a ``pk`` it is the page of the entries that name no project, which the project flow shows as
its Unknown project: the same three groups, read for ``revenue_project`` and ``cost_project`` being empty.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | `None` |
