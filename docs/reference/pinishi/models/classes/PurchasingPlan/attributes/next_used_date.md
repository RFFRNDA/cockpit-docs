# next_used_date

When the goods still on the way are first needed, or None once every shipment arrived.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Each shipment has its own use date (`Shipment.used_date`), so the batch
is due by `awaited_shipment`'s. A batch with no shipment has not arrived
and is due by its own date.
