# add_installments

Add lines for `installments`, put there by `by`; returns the number of lines created.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def add_installments(installments, by=None)
```

## Remarks

Only a draft takes lines: one under review is locked. Any Treasury person may add to any draft; `by` is
recorded on each new line (`PaymentBatchLine.added_by`) and is None when nobody in particular does it.
Already in this batch: skipped. Not free (see `InstallmentQuerySet.free`:
in another batch still open, approved by the CEO in a finalized batch,
or paid) or its AP not open (paid, cancelled, or in an unrecognised
ERP status): the whole call fails.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installments` | - | - |
| `by` | - | `None` |
