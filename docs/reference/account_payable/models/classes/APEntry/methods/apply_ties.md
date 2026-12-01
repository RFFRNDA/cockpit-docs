# apply_ties

`by`, who proposes payments (Treasury), ties each of `pairs` (`suggest_ties`), then sizes the installment left to pay.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def apply_ties(pairs, by)
```

## Remarks

All or none, under the lock of this AP. A pair already tied is skipped, so confirming twice changes
nothing the second time. Each tie follows the rules of `ErpPayment.link_to_installment` (`_refuse_tie`), which
refuses a dead payment and an installment another live payment pays. Works on an AP of any status, as that
does: it is bookkeeping.
The part of an approval a smaller payment left unused is not carried: what the bill still owes goes to
the one installment that is still editable and paid by nothing, or becomes an installment of its own when
none is left (see `_size_unpaid_installment`), and needs approving again. Several such installments are
left as they are, and the answer says so.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `pairs` | - | - |
| `by` | - | - |
