# Attributes (HeldErpPayment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal pembayaran ERP yang ditahan sebelum masuk ke ledger AP. |
| [counted_with](counted_with.md) | - | Relasi many-to-many ke `ErpPayment` lain di ledger yang ikut dihitung saat penahanan karena melebihi sisa tagihan. |
| [currency_symbol](currency_symbol.md) | - | Simbol mata uang pembayaran ERP yang ditahan. |
| [document_holders](document_holders.md) | - | Relasi many-to-many ke `APEntry` yang sama-sama memegang dokumen LC/SKBDN saat penahanan `HOLD_DOCUMENT_TWICE`. |
| [first_seen](first_seen.md) | - | Timestamp pertama kali sync menahan pembayaran ini. |
| [number_payment](number_payment.md) | - | Nomor pembayaran ERP yang sedang ditahan. |
| [objects](objects.md) | - | Manager bawaan `HeldErpPayment` yang menggunakan `GuardedQuerySet`. |
| [partner_name](partner_name.md) | - | Nama partner penerima dari ERP untuk identifikasi baris pada halaman Needs attention. |
| [payment_date](payment_date.md) | - | Tanggal penerimaan pembayaran dari ERP. |
| [payment_id](payment_id.md) | - | ID unik `account_payment` di ERP yang ditahan oleh sync. |
| [reason](reason.md) | - | Kode alasan penahanan pembayaran (`HOLD_NO_INSTRUMENT`, `HOLD_NO_NUMBER`, `HOLD_DOCUMENT_TWICE`, `HOLD_OVER_THE_BILL`, atau `HOLD_REMAINDER`). |
| [voucher_no](voucher_no.md) | - | Salinan teks voucher pembayaran ERP (maksimal 255 karakter) sebagai acuan perbaikan. |
| [waits_for](waits_for.md) | - | Nomor pembayaran remainder induk yang ditunggu penyelesaiannya pada penahanan bertipe `HOLD_REMAINDER`. |
