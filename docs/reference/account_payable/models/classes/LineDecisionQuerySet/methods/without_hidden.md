# without_hidden

Leave out the approval cells of the columns a reader may not read yet: the one rule for every reader of cells.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `LineDecisionQuerySet`

```python
def without_hidden(hidden)
```

## Remarks

`hidden` is `{batch id: user ids}`, each from `PaymentBatch.hidden_column_ids`. Review answers stay: the people with
a column in the Treasury review read each other's before the submit.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `hidden` | - | - |
