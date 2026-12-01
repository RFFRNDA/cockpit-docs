# Attributes (APEntry)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [aging_start](aging_start.md) | - | The day this AP's age counts from, or None: by the `AgingRule` of the day it was received. |
| [amount](amount.md) | - | Nominal total tagihan AP dalam satuan `currency` yang disinkronkan dari jumlah pembayaran ERP aktif untuk AP asal ERP. |
| [amount_idr](amount_idr.md) | - | Properti yang mengonversi `amount` ke IDR menggunakan kurs pada `treasury_received_date` atau hari ini. |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi (`vendor`, `erp_payments`) yang di-prefetch oleh `audit.batch` sebelum penghapusan AP agar log audit tidak memicu query tambahan. |
| [bill_remaining](bill_remaining.md) | - | What ERP says is left to pay on the vendor bills this AP claims, or None. |
| [btd_vers](btd_vers.md) | - | The BTD/VER numbers in the Check No of this AP's payments, each once, sorted: what vendors quote about it. |
| [currency](currency.md) | - | Relasi opsional ke `Currency` mata uang tagihan AP, atau null jika bermata uang IDR. |
| [description](description.md) | - | `label` with vendor and amount, to tell one AP from another. |
| [document_number](document_number.md) | - | Nomor dokumen AP untuk baris impor LC/SKBDN atau CSV yang juga dipakai mencocokkan debit di ERP. |
| [draws_on_facility](draws_on_facility.md) | - | Paid by drawing on a facility, so not out of the cash a proposal counts (`PaymentBatch._cash_ids`). |
| [from_erp](from_erp.md) | - | Whether any ERP payment stands behind this AP: the count of `with_payment_preview` when the row has it, else a cheap exists query. |
| [instrument](instrument.md) | - | Relasi opsional ke `PaymentInstrument` untuk jenis instrumen penyelesaian pembayaran seperti TT, LC, atau SKBDN. |
| [is_cancelled](is_cancelled.md) | - | Properti boolean yang bernilai benar ketika status AP ini adalah `'cancelled'`. |
| [is_imported](is_imported.md) | - | Made by the LC/SKBDN import: the document, not ERP, decides its amount and vendor. |
| [is_open](is_open.md) | - | Properti boolean yang bernilai benar ketika status AP ini adalah `'open'`. |
| [is_paid](is_paid.md) | - | Properti boolean yang bernilai benar ketika status AP ini adalah `'paid'`. |
| [is_termin](is_termin.md) | - | Whether this AP is paid in pieces: more than one live ERP payment, or more than one installment. |
| [is_unrecognised](is_unrecognised.md) | - | Properti boolean yang bernilai benar ketika status AP ini adalah `'unrecognised'`. |
| [label](label.md) | - | How treasury names this AP on screen: its numbers, else vendor and amount. |
| [number](number.md) | - | The one number to label this AP with, '' without any. |
| [numbers](numbers.md) | - | ERP payment numbers, the original first; else the document number. |
| [objects](objects.md) | - | Manager bawaan `APEntry` yang menggunakan `APEntryQuerySet`. |
| [payee_name](payee_name.md) | - | Who ERP paid: the vendor's name, else the name of the partner of the first payment that has one, else ''. |
| [payment_preview](payment_preview.md) | - | `PaymentPreview`: the first `PAYMENT_PREVIEW` ERP payments of this AP and how many it has. |
| [payment_progress](payment_progress.md) | - | `PaymentProgress` of this AP, or None while it has no amount. Needs `with_payment_progress`. |
| [payment_text](payment_text.md) | - | How this LC or SKBDN is paid as a line of a proposal says it (`PaymentMethod.describe`); empty for any other payable. |
| [project_codes](project_codes.md) | - | The codes of `projects`, comma-joined; '' without any. Reads through `.all()` for a prefetch. |
| [project_labels](project_labels.md) | - | Each of `projects` as the project writes itself, ordered by code; empty without any. Reads through `.all()` for a prefetch. |
| [projects](projects.md) | - | Relasi many-to-many ke `Project` melalui model perantara `APEntryProject`. |
| [short_label](short_label.md) | - | `label` for a control that names its row: the first number and how many payments follow it, never all of them. |
| [treasury_received_date](treasury_received_date.md) | - | Tanggal dokumen diterima operasional treasury yang menjadi tanggal acuan konversi kurs IDR. |
| [unpaid_amount](unpaid_amount.md) | - | What of `amount` is not paid yet, in the AP's currency, or None while it has no amount. |
| [vendor](vendor.md) | - | Relasi opsional ke `Vendor` pihak ketiga penerima pembayaran, atau null untuk pembayaran internal. |
| [voucher_date](voucher_date.md) | - | Tanggal pembuatan voucher di ERP (`transfer_date`) yang dipakai untuk menghitung umur AP saat `AgingRule` memilih `voucher`. |
