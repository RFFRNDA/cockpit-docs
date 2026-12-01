# with_counts

Each import with how many of its numbers went where: `recorded_count`, `drafted_count`, `left_out_count` (already in a proposal, listed twice, or paying the same installment as another), `added_later_count` (found in no AP then, and recorded or drafted by an import after it, of the kind `by` works in) and `not_added_count` (every other outcome: a problem, or the list refused).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentNumberImportQuerySet`

```python
def with_counts(by)
```

## Remarks

Each count is `distinct`: a search by number filters `rows` again after this, which joins them a second time,
and a plain count would then multiply by the numbers that matched.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
