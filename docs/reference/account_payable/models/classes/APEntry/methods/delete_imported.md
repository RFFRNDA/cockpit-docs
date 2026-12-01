# delete_imported

`by`, who holds the Delete level of `rbac.LC`, deletes this AP and its installments; returns how many installments went.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def delete_imported(by, expected=None)
```

## Remarks

Atomic. It locks the AP, every proposal that holds one of its lines and its installments, then reads`deletion_refusal` and `deletion_plan` again under them. `expected` is the plan `token` the person saw in the
dialog: another plan under the lock is refused as `changed_meanwhile` with nothing deleted, so a line, an answer
or a payment nobody was told of never goes. None skips that check.
Its lines leave the proposals at any stage, as `PaymentBatch.remove_lines` takes them out; the other lines of
those proposals stay. The reviewers whose answers went with them are told
(`notifications.answers_dropped_with_ap`). The manual payments on its installments go with it. A line the CEO
already answered goes too, with the answer, as in a proposal that is discarded (`PaymentBatch.discard`), and
the dialog says how many answers are lost. The Delete level of `LC` is the one permission this action asks: the
lines in proposals and the manual payments are part of the payable, so they need no level of `PROPOSALS`
(`md_files/design/33`, principle 2). One row in the audit log says who deleted what, out of which proposals,
with how many answers and which manual payments: the facts are written before the row goes.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `expected` | - | `None` |
