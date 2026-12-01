# Attributes (PricedBalance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [carried](carried.md) | `bool` | Penanda boolean apakah saldo berasal dari tanggal penulisan yang berbeda dari hari acuan proposal. |
| [idr](idr.md) | `Decimal \| None` | Nominal saldo dalam IDR setelah dikalikan kurs pada pin atau hari acuan, atau None jika kurs tidak tersedia. |
| [rate](rate.md) | `Decimal \| None` | Nilai kurs IDR per unit mata uang asing yang digunakan, atau None untuk IDR maupun mata uang tanpa kurs. |
| [rate_day](rate_day.md) | `object` | Tanggal kurs yang dipakai pada saldo draft, atau None untuk IDR, mata uang tanpa kurs, atau saldo yang sudah dipin. |
| [row](row.md) | `OpeningBalance` | Instance `finance.OpeningBalance` sumber saldo kas yang dinilai. |
| [shared](shared.md) | `list` | Daftar label proposal lain yang juga memakai baris `OpeningBalance` yang sama. |
