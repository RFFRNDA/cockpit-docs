# record

A recorded batch of `installments`, made by `by`, who proposes payments (Treasury); returns it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def record(by, installments, note='')
```

## Remarks

For a list of payments already posted in ERP: ERP has no object for the run they were paid in, so
Treasury's list is the only record. The batch is closed at once, with no decisions and no finalizer, and
takes nothing from the CEO's: an installment the CEO approved, or one on a line of an open batch or of
another recorded batch, is refused, as is one not paid. All or none. `note` is the title Treasury gave it, if any;
the days its payments were posted are not stored, `posted_range` reads them from the payments.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `installments` | - | - |
| `note` | - | `''` |
