# arrival

Keadaan kedatangan batch, dibaca dari pengirimannya saja.

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

## Remarks

Arrival lives in `Shipment` only. The batch column `actual_end` once
answered the same question for batches without shipments; migration
0052 turned each filled one into shipment 1 and dropped it, so a batch
delivered at once is a batch with one shipment. A batch with none has
not arrived.
`tanggal` adalah kedatangan **terakhir** yang tercatat, bukan yang
pertama: yang ditanyakan orang saat membaca satu baris adalah sejak
kapan batch itu lengkap. `bertahap` berarti batch punya daftar
pengiriman.

Memakai `all()` supaya `prefetch_related` di view terpakai.
