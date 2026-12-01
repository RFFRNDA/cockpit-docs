# paying_payments

The ERP payments tied to this installment, in `payment_id` order: the one tied to it and those that also pay it.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `Installment`

## Remarks

An AP's payments that no installment holds (`UNTIED`, which the AP window counts the same way; `also_pays` only comes with a tied `installment`) belong to none of its installments. Read from the prefetch of `erp_payments` and `also_paid_by` when there is one.
