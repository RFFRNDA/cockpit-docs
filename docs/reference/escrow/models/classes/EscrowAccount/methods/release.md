# release

Pay `milestone` out of this account, checked against the ledger balance.

## Definition

- **Type:** Method
- **Namespace:** `escrow.models`
- **Class:** `EscrowAccount`

```python
def release(milestone)
```

## Remarks

The account row is locked before the balance is read, so two approvals
cannot both pass the check on the same money. Raises ValidationError
(`not_releasable`, `insufficient_escrow`) and writes nothing.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `milestone` | - | - |
