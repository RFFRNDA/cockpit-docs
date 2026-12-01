# is_visible_to

Whether the viewer may read this campaign: its page and its files.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Campaign`

```python
def is_visible_to(internal)
```

## Remarks

`internal` is whether the viewer works on the PT PAL side of the module
(`kemampuan.sisi_internal`), as opposed to only investing in it. The
page passes the answer for the account its persona selects and the
media route the answer for the account itself, so the status test
lives here once.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `internal` | - | - |
