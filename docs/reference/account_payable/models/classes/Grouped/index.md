# Grouped

What `Vendor.group` did: the name of the vendor that stays, the name of the one that went, and how many APs moved.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class Grouped
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [gone](attributes/gone.md) | Nama vendor yang dihapus dan dileburkan ke dalam vendor tujuan. |
| [kept](attributes/kept.md) | Nama vendor yang dipertahankan setelah pengelompokan. |
| [moved](attributes/moved.md) | Jumlah `APEntry` yang dipindahkan dari vendor yang dihapus ke vendor tujuan. |
