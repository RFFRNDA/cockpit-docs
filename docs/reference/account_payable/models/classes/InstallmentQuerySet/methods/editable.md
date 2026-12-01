# editable

Never in a batch and with no payment out, posted in ERP or recorded by treasury: what may still change or go.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def editable(draft_of=None)
```

## Remarks

Stricter than `free`: an installment a finalized batch once listed is
history, and one a posted payment realizes no longer stands for a plan. A
payment that is only a draft, or died, is no money out, so the installment it
is tied to may change or go: the payment comes loose (`ErpPayment.installment`
is SET_NULL) and `APEntry.link_payments` ties it again to a termin of its amount.

With `draft_of`, the person editing: when they may propose payments (Treasury), a line of a draft-phase proposal
(`PaymentBatchQuerySet.drafts`) does not hold the installment: its amount and due date may change under the
line, which only goes when treasury takes it out of the proposal (`set_installments`). Any Treasury person may
edit any draft, but a proposal under review is locked, so its lines still hold, and so do they for anyone who
cannot propose.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `draft_of` | - | `None` |
