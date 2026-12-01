# post

Membaca JSON `tranche_id` dan `action` dari request, mengunci tranche dalam transaksi atomik lalu memanggil `apply()`, dan mengembalikan HTTP 400 jika terjadi `ValidationError`.

## Definition

- **Type:** Method
- **Namespace:** `financing_partner.views`
- **Class:** `SCFTrancheActionView`

```python
def post(request)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
