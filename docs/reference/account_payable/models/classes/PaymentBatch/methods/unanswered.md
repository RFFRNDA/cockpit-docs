# unanswered

`[(user, lines left)]`: each column of a proposal in the matrix, the final one included, that has lines still to answer.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def unanswered()
```

## Remarks

Empty outside the matrix. The lines are those that want an answer (`_first_stage`), so a line ERP has moved past
is nobody's to answer.
