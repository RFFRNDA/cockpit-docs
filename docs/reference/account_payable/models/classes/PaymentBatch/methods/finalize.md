# finalize

`by`, who may finalize (the CEO), closes the batch; their column becomes the decision.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def finalize(by, expected=None)
```

## Remarks

`expected` is the `starting_digest` the person read; when the answers they start from have changed since (a
column answered the other way), nothing is written (`changed`). None skips the check.

Two batches may hold the same installment while both are in review.
Locking the installments and re-checking under the lock makes the
second finalize that approves an already approved installment fail
whole instead of paying it twice.

A line ERP moved past (`stale_lines`) needs no decision and is never approved here: a paid one was paid before
anyone approved it, which the audit rule `paid_without_approval` must go on finding, and a cancelled one has
no payment to approve. The CEO's approval of such a line, written before ERP moved past it, is dropped, not
turned into a rejection in their name, so the line stays undecided; a cancelled one's installment is free
again. A rejection the CEO wrote themselves stays. Returns the number of approvals dropped.

A line the CEO has not answered takes the answer the columns before hers agreed on (`starting_answers`), which
is written in her column here, as hers. The columns before hers having answered every line is what makes
those answers exist at all, so a proposal where they have not leaves her the lines to decide herself.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `expected` | - | `None` |
