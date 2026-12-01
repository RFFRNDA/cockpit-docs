# save

Mengisi otomatis `funding_amount`, `currency`, dan `yard_maturity_date` bila kosong, lalu mengunci `ProjectFinancingFacility` saat pembuatan baru dan menjalankan `full_clean()` sebelum menyimpan dalam transaksi atomik.

## Definition

- **Type:** Method
- **Namespace:** `financing_partner.models`
- **Class:** `SupplyChainFinancingTranche`

```python
def save(*args, **kwargs)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `args` | - | `()` |
| `kwargs` | - | `{}` |
