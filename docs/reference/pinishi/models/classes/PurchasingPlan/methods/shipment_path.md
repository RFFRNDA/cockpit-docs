# shipment_path

Rantai tahap satu pengiriman batch ini.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

```python
def shipment_path(shipment)
```

## Remarks

Aktivitas tanpa pengiriman (tahap batch, dan catatan lama sebelum
pengiriman bisa dipilih) berlaku untuk semua pengirimannya; aktivitas
yang menunjuk satu pengiriman hanya berlaku untuknya. Tahap terakhir
dijaga kedatangan pengiriman itu sendiri, bukan kedatangan batch.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `shipment` | - | - |
