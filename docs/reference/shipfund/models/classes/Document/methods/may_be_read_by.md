# may_be_read_by

Whether `user` may open this file through the media route.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Document`

```python
def may_be_read_by(user)
```

## Remarks

The route takes this answer instead of its per-app check, so it starts
from that check. KYC files are one person's identity documents and
financial proof names amounts placed by individual people: besides
ShipFund access, KYC needs the review desk (and is also open to its
owner) and financial proof needs whoever uploads it. Files that hang off
a campaign follow that campaign's own visibility, so a campaign nobody
has been offered keeps its files closed.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
