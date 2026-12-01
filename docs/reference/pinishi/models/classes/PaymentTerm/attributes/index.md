# Attributes (PaymentTerm)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [instrument](instrument.md) | - | Instrumen pembayaran yang digunakan pada bagian termin ini berdasarkan `PaymentInstrument`. |
| [paid_totals](paid_totals.md) | - | `(currency, total)` of the installments paid so far, one per currency, never summed across. |
| [percentage](percentage.md) | - | Persentase porsi pembayaran untuk instrumen ini terhadap total pembayaran aktivitas. |
| [persen_ringkas](persen_ringkas.md) | - | Persentase tanpa nol di belakang koma, mis. "15" bukan "15.00". |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` melalui `purchasing_activity` induknya. |
| [purchasing_activity](purchasing_activity.md) | - | FK ke `PurchasingActivity` yang memiliki termin pembayaran ini. |
