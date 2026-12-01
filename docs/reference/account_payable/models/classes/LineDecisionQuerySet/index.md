# LineDecisionQuerySet

QuerySet kustom untuk `LineDecision` yang memfilter sel finalizer, sel tampil di matrix, kolom tersembunyi, serta mencatat jawaban.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.QuerySet`

```python
class LineDecisionQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [answer](methods/answer.md) | Write `by`'s answer on `line` in `stage`, with the remark she gave it; returns the `LineDecision`. |
| [in_matrix](methods/in_matrix.md) | The cells the matrix draws: at most one per line and person. |
| [of_finalizers](methods/of_finalizers.md) | The decision of a finalized batch: the approval cells of whoever finalized it. |
| [without_hidden](methods/without_hidden.md) | Leave out the approval cells of the columns a reader may not read yet: the one rule for every reader of cells. |
