# derive_locked

`{pk: DerivedInstallments}` of `derive_installments` for each of the payables `ids`, held locked and open.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def derive_locked(ids, follow=True)
```

## Remarks

Every payable is read once and the changes are written in blocks, so the statements do not follow the number of
payables or of payments. The rows left are the ones a call per payable in key order leaves. A payable that
depends on another of `ids` (a payment tied to the installment of another payable, or one that also pays it)
is derived alone, after the ones before it, so it reads what they left.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `ids` | - | - |
| `follow` | - | `True` |
