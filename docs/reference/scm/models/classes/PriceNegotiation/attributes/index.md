# Attributes (PriceNegotiation)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bid_response](bid_response.md) | - | Relasi OneToOneField ke `VendorBidResponse` yang sedang dinegosiasikan. |
| [counter_unit_price](counter_unit_price.md) | - | Harga satuan penawaran balik dari vendor yang bersifat opsional. |
| [created_at](created_at.md) | - | Timestamp waktu dimulainya catatan negosiasi harga. |
| [negotiation_log](negotiation_log.md) | - | Catatan riwayat komunikasi dan umpan balik selama negosiasi harga. |
| [status](status.md) | - | Status negosiasi dengan pilihan `'NEGOTIATING'`, `'AGREED'`, atau `'REJECTED'`. |
| [target_unit_price](target_unit_price.md) | - | Harga satuan target yang diajukan pihak yard dalam negosiasi. |
| [updated_at](updated_at.md) | - | Timestamp pembaruan terakhir pada catatan negosiasi harga. |
