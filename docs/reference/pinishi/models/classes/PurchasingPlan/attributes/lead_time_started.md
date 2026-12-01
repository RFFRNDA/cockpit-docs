# lead_time_started

Production or a later stage is recorded on the batch, or a shipment arrived, so the lead time runs.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Production serves every shipment (`SHIPMENT_STAGES`), so this reads all activities. Read off the slowest
shipment's path, a batch whose first shipment had arrived counted as not in production yet and was
projected late by its whole lead time (17 Nov 2026).
