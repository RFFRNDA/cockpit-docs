# in_matrix

The cells the matrix draws: at most one per line and person.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `LineDecisionQuerySet`

```python
def in_matrix()
```

## Remarks

A person who answered in the Treasury review and also holds the final approval (`ReviewParticipant.approves_too`)
has two rows on a line, her review answer and her approval. The matrix draws the approval, so her review row is
left out; everyone else's rows are drawn whatever their stage.
