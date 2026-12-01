# evidence_version

A hash of what the alert says and every row behind it, so an agent's reading of it can be dated.

## Definition

- **Type:** Method
- **Namespace:** `fraud_detection.models`
- **Class:** `Alert`

```python
def evidence_version(records=None)
```

## Remarks

Reviewer decisions are left out: a decision changes what is done about the evidence, not the
evidence. Snapshots are hashed whole, sorted, though `record` never rewrites one: a rescan
that did would change the version instead of passing for the same evidence. `records` takes
the alert's rows when the caller already holds them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `records` | - | `None` |
