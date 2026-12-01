# Attributes (PriceDeal)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved_at](approved_at.md) | - | Timestamp waktu persetujuan kesepakatan harga oleh pihak yard. |
| [approved_by_yard](approved_by_yard.md) | - | Penanda boolean apakah kesepakatan harga telah disetujui oleh pihak yard. |
| [deal_date](deal_date.md) | - | Tanggal tercapainya kesepakatan harga final antara yard dan vendor. |
| [final_currency](final_currency.md) | - | Kode mata uang tiga huruf untuk harga kesepakatan final. |
| [final_unit_price](final_unit_price.md) | - | Harga satuan final yang disepakati dengan nilai minimal 0. |
| [negotiation](negotiation.md) | - | Relasi OneToOneField ke `PriceNegotiation` yang menghasilkan kesepakatan harga ini. |
