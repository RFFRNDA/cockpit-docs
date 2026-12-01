# Methods (PaymentNumberImportQuerySet)

| Method | Description |
| :--- | :--- |
| [newest_first](newest_first.md) | The imports as the history reads them: the newest first, the later pk first among equals. |
| [of_kind](of_kind.md) | The imports of the same kind as `by` works in, a trial run (a demo persona's) or a real one, as`PaymentBatchQuerySet.of_kind` tells the proposals apart: an import of one kind points at proposals of that kind. |
| [with_counts](with_counts.md) | Each import with how many of its numbers went where: `recorded_count`, `drafted_count`, `left_out_count` (already in a proposal, listed twice, or paying the same installment as another), `added_later_count` (found in no AP then, and recorded or drafted by an import after it, of the kind `by` works in) and `not_added_count` (every other outcome: a problem, or the list refused). |
