# PriceDealDetailView

View untuk meninjau dan menyetujui rincian `PriceDeal` hasil negosiasi.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `View`

```python
class PriceDealDetailView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Menampilkan form `PriceDealForm` untuk objek `PriceDeal` yang diminta pada template `scm/price_deal.html`. |
| [post](methods/post.md) | Menyimpan pembaruan `PriceDealForm` dan membuat atau mengarahkan ke draft `PurchaseOrderIssue` bila deal disetujui yard. |
