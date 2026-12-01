# start_step

The `BusinessProcess` stage that `start_by` is the deadline for, or None while there is no `start_by`.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

`OPEN_LC` or `OPEN_SKBDN` while that instrument still has to open: the batch records its opening stage, or a
payment step paid by it (how batches recorded it before the opening stages existed), and neither the
"Opened" stage nor that payment step is done. Read from the batch's own activities, not its origin's stage
path: an LC on a Lokal batch is an LC. Otherwise `PRODUCTION`, also for TT or no instrument written.
