# review

The state of PR and PO data in IM4, as counts, for review; no value here is estimated.

## Definition

- **Type:** Function
- **Namespace:** `warehouse.views`

```python
def review(request)
```

## Remarks

`project` narrows it to one project, the same parameter Rencana Pengadaan takes, so the tabs carry it across.
A project without PR in IM4 gets no counts rather than the whole of IM4's under its name.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
