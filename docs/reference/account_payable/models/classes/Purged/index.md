# Purged

What `APEntry.purge_unpayable` took out: the ERP ids of the payments, and whether the AP went with them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class Purged
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [entry_gone](attributes/entry_gone.md) | Penanda boolean apakah `APEntry` ikut terhapus karena tidak tersisa pembayaran apa pun di dalamnya. |
| [payments](attributes/payments.md) | Frozenset berisi ERP `payment_id` dari seluruh pembayaran yang dikeluarkan dari ledger oleh `purge_unpayable`. |
