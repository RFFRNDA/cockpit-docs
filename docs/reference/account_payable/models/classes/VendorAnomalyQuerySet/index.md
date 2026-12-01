# VendorAnomalyQuerySet

QuerySet kustom untuk `VendorAnomaly` yang memfilter anomali terbuka maupun anomali yang ditutup sejak waktu tertentu.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.QuerySet`

```python
class VendorAnomalyQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [closed_since](methods/closed_since.md) | Memfilter `VendorAnomaly` yang ditutup oleh review pada atau setelah timestamp `when`. |
| [open](methods/open.md) | Memfilter `VendorAnomaly` yang masih terbuka dengan `closed_in` bernilai null. |
