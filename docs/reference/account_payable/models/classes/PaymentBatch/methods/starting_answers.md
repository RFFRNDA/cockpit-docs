# starting_answers

`{line pk: (approved, remark)}`: what the columns before the final one answered alike, once they all answered.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def starting_answers()
```

## Remarks

It is what the final column starts from, drawn to whoever finalizes and written as her answer when she answers
a line or finalizes (`finalize`). Not before every one of those columns has answered every line: that is the
lead's call of 18 Nov 2026. Nothing is stored: those columns may still change an answer, and a stored cell
could not be told from one she ticked herself. A line they differ on has none, and she decides it.
