# investor_saat_ini

Investor yang sedang dilihat halaman ini.

## Definition

- **Type:** Function
- **Namespace:** `shipfund.views`

```python
def investor_saat_ini(request)
```

## Remarks

Nama lama untuk `persona.investor_terlihat`, dipertahankan karena dipanggil
dari banyak view. Jawabannya satu tempat supaya menu di header, tombol di
halaman campaign, dan penjaga di `ButuhInvestor` tidak bisa berbeda pendapat.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
