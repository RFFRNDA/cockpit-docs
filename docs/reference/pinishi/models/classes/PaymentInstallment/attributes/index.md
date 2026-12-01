# Attributes (PaymentInstallment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal uang yang dibayarkan pada termin cicilan ini. |
| [currency](currency.md) | - | Mata uang pembayaran berdasarkan pilihan `Currency` dengan bawaan `IDR`. |
| [paid_on](paid_on.md) | - | Tanggal dilakukannya pembayaran cicilan. |
| [payment_term](payment_term.md) | - | FK ke `PaymentTerm` tujuan dari pembayaran cicilan ini. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` melalui `payment_term` induknya. |
