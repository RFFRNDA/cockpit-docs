# Attributes (TiePair)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [covers](covers.md) | `tuple` | Tuple `Installment` tambahan yang ikut dilunasi oleh kelebihan pembayaran berstatus posted. |
| [difference](difference.md) | `Decimal` | Selisih antara nominal pembayaran dengan jumlah nominal `installment` dan `covers`. |
| [displaces](displaces.md) | `tuple` | Tuple `ErpPayment` belum posted yang tautan otomatisnya ke `installment` akan digantikan oleh pembayaran posted ini. |
| [installment](installment.md) | `Installment` | Instance `Installment` tujuan pada pasangan tautan yang disarankan. |
| [payment](payment.md) | `ErpPayment` | Instance `ErpPayment` yang disarankan untuk ditautkan ke `installment`. |
