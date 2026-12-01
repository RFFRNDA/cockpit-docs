# title

What people call the proposal: its title (`note`), or `default_title` when there is none.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

A proposal made through `create_draft` or `record` is born with `default_title` stored as its `note`, which its
people edit (`set_note`), so the name stored is the one shown. The fall back is for a title cleared since, and for
proposals made before the title was stored (an empty `note`), which are not rewritten: the week name they
derive stays right for them. The detail page, the list, the PDF and the notices read this and `label`.
