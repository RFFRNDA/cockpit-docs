# disputed

Lines on which two people answered differently, one approving and another rejecting.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchLineQuerySet`

```python
def disputed(hidden)
```

## Remarks

A column that has not answered takes no side, so a line waiting on one more person is not disputed. Read the
same way by the proposal list's count and by the page's filter, which is why it is here and not in either.`hidden` is as for `LineDecisionQuerySet.without_hidden`: those columns take no side either, so a line is not
marked on the word of a column the reader cannot see.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `hidden` | - | - |
