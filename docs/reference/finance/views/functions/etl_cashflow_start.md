# etl_cashflow_start

Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def etl_cashflow_start(request)
```

## Remarks

Haknya diperiksa lagi di sini walau tombolnya memang cuma dirender untuk
admin: POST-nya bisa dikirim tanpa lewat halaman ini. Begitu juga keadaan
ClickHouse -- yang dipakai layar bisa saja potret beberapa menit lalu.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
