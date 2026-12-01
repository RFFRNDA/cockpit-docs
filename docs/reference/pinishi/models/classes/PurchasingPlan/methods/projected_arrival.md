# projected_arrival

Tanggal paling cepat barangnya bisa tiba selama lead time-nya belum berjalan, atau None.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

```python
def projected_arrival(today)
```

## Remarks

Lead time dibaca seperti tim pengadaan membacanya: produksi ditambah
pengiriman, berjalan sesudah pembayaran. Batch yang belum punya catatan
di Production atau tahap sesudahnya karena itu tiba paling cepat `today`
ditambah lead time-nya. None begitu tahap itu tercatat, kalau lead time
belum berbentuk angka, atau kalau barangnya sudah lengkap tiba.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |
