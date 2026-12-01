# start_by

The last day the lead time can start for the goods to arrive by `next_used_date`, or None.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Lead time runs after payment (`projected_arrival`), so payment and production must start no later than
the use date less the lead time. None once the lead time runs, or when the date or the lead time is
missing. The same subtraction as `scm.lead_time.order_by`, from the batch's own dates.
