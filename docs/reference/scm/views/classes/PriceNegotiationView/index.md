# PriceNegotiationView

View untuk mengelola proses negosiasi harga atas sebuah `VendorBidResponse`.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `View`

```python
class PriceNegotiationView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Mengambil atau menginisialisasi `PriceNegotiation` dengan target awal 90% harga penawaran lalu merender `scm/negotiate.html`. |
| [post](methods/post.md) | Menyimpan `PriceNegotiationForm` dan mengarahkan ke halaman `PriceDeal` bila disepakati atau kembali ke daftar bid. |
