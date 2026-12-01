# discard_refusal_for

Why `by` cannot discard this proposal as a `DiscardRefusal`; None when they can. The one rule of the discard.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def discard_refusal_for(by)
```

## Remarks

`discard`, the Discard button and the list's trash all read it, in the order a reader can act on it: a person
who may discard at all, then a draft (a proposal under review must be returned to draft first), then whether
the draft is empty or `by` submits drafts. Whoever holds the Delete level of `PROPOSALS` (full access does)
is refused nothing: any stage goes, the decisions made on its lines with it. Otherwise only a draft goes, on
purpose: a proposal in review has a column the CEO may have decided in, so taking it back is not Treasury's
call. A holder of `SUBMIT` (the head of Treasury) may discard any draft, a person who only builds proposals
(the Create level) only an empty one, since the lines are shared work.

It reads the status and the lines as they are loaded; `discard` calls it again under the lock.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
