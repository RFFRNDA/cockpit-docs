# set_installments

Bring this AP's editable installments to `rows`, a list of `(id or None, amount, due_date)`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def set_installments(rows, by=None)
```

## Remarks

A row with an id updates that installment, one without is new, and an
editable installment missing from `rows` is deleted, except one on a line
of a draft-phase proposal (when `by` may propose payments), which is updated in place and refused when
missing. A changed amount or due date drops the reviewer's decisions on its line (`PaymentBatchLine.figures_changed`).
Installments that are not editable are never touched: naming one raises,
and they still count toward the cap "installments never exceed `amount`".
More than `MAX_INSTALLMENT_ROWS` rows are refused before anything is read or written.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `by` | - | `None` |
