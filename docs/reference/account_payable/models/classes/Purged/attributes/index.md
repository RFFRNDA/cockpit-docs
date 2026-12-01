# Attributes (Purged)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [entry_gone](entry_gone.md) | `bool` | Penanda boolean apakah `APEntry` ikut terhapus karena tidak tersisa pembayaran apa pun di dalamnya. |
| [payments](payments.md) | `frozenset` | Frozenset berisi ERP `payment_id` dari seluruh pembayaran yang dikeluarkan dari ledger oleh `purge_unpayable`. |
