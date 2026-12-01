# KindChoice

The Goods, Services and Other chips: an AP holding both vendor code endings is in Goods and in Services.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.views`
- **Bases:** `Choice`

```python
class KindChoice(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

## Methods

| Method | Description |
| :--- | :--- |
| [apply](methods/apply.md) | Menyaring queryset `APEntry` berdasarkan pilihan jenis barang/jasa/lainnya melalui `with_payment_kind` dan `KIND_FILTERS`. |
