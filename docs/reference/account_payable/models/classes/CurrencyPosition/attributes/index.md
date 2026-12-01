# Attributes (CurrencyPosition)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved](approved.md) | `Decimal` | Total nominal yang disetujui pada kolom proposal dalam satuan mata uang `symbol`. |
| [balance](balance.md) | `Decimal \| None` | Sisa kas yang tersedia pada mata uang `symbol` setelah dikurangi persetujuan tunai, atau None bila proposal tidak bertumpu pada saldo kas. |
| [prefix](prefix.md) | - | How a screen writes the currency before an amount: `Rp` for rupiah, else the symbol. |
| [symbol](symbol.md) | `str` | Kode simbol mata uang dari posisi kas proposal tersebut. |
