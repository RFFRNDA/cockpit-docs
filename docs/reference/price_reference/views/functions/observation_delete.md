# observation_delete

Endpoint POST yang memeriksa izin tulis, menghapus `PurchaseObservation` bertanda manual, dan menyegarkan `manual_count` komponen.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def observation_delete(request, pk: int)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | `int` | - |
