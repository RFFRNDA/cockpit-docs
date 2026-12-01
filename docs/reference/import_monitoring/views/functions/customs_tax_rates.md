# customs_tax_rates

Tarif pajak impor beserta bentuk persennya untuk label di halaman.

## Definition

- **Type:** Function
- **Namespace:** `import_monitoring.views`

```python
def customs_tax_rates()
```

## Remarks

Halaman customs menghitung estimasi pajak di browser supaya angkanya
berubah seketika saat nilai declared diketik. Supaya perhitungan itu tidak
jadi salinan kedua dari yang dipakai `api_pay_pib`, tarifnya dikirim dari
sini, bukan ditulis lagi di JS-nya.
