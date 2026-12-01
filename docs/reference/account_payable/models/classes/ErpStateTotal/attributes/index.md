# Attributes (ErpStateTotal)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | `Decimal` | Total nominal gabungan seluruh `ErpPayment` milik AP pada status `state`. |
| [badge](badge.md) | `tuple` | Tuple `(label, tone)` untuk rendering badge status dari `ErpPayment.badge_for`. |
| [count](count.md) | `int` | Jumlah dokumen `ErpPayment` pada status `state`. |
| [state](state.md) | `str` | Nilai string status pembayaran ERP yang diringkas. |
