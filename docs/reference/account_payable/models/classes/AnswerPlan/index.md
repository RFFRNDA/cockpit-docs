# AnswerPlan

What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class AnswerPlan
```

## Remarks

`total` lines are in scope. Of them `fresh` have no answer yet, `changed` hold the opposite answer and are
rewritten, `same` already hold this answer and stay untouched, and `skipped` are lines ERP paid or cancelled that
an approval cannot touch (`decide` refuses them). An answer with a remark also rewrites the remark of the `same`
lines whose remark differs, which are then `reworded` and no longer `same`. `token` digests the set and what each
line holds now, the remark it holds included: posted back, it makes the click write what the person read.`write` are the lines written.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [changed](attributes/changed.md) | - |
| [covered](attributes/covered.md) | The lines that hold this answer when it is done: all but the ones skipped. |
| [fresh](attributes/fresh.md) | - |
| [reworded](attributes/reworded.md) | - |
| [same](attributes/same.md) | - |
| [skipped](attributes/skipped.md) | - |
| [token](attributes/token.md) | - |
| [total](attributes/total.md) | - |
| [write](attributes/write.md) | - |
| [writes](attributes/writes.md) | - |
