# Attributes (ErpPayment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [also_pays](also_pays.md) | - | Relasi many-to-many ke `Installment` tambahan milik AP yang ikut dibayar oleh kelebihan nominal pembayaran berstatus posted. |
| [amount](amount.md) | - | Nominal dokumen pembayaran ERP dalam mata uang `APEntry` terkait. |
| [badge](badge.md) | - | `(label, tone)` of this payment's state for the pages; tone '' is neutral. |
| [check_no](check_no.md) | - | Teks bebas kolom Check No (`account_move.ref`) dari ERP yang dapat memuat nomor BTD/VER atau tanggal jatuh tempo. |
| [entry](entry.md) | - | Relasi foreign key ke `APEntry` induk tempat pembayaran ERP ini dikelompokkan. |
| [erp_changed_at](erp_changed_at.md) | - | Timestamp `write_date` terbaru antara pembayaran dan jurnalnya di ERP saat terakhir disinkronkan. |
| [installment](installment.md) | - | Relasi opsional ke `Installment` utama yang direalisasikan oleh pembayaran ini. |
| [installment_link](installment_link.md) | - | Penanda mekanisme tautan installment (`auto`, `hand`, `released`, atau `legacy`). |
| [is_paid](is_paid.md) | - | Properti boolean yang bernilai benar ketika `state` pembayaran ini berstatus `PAID_STATE`. |
| [joined_via](joined_via.md) | - | Kode penanda alasan penggabungan pembayaran ke AP oleh sync (`created`, `reissue`, `bill`, `notes`, atau `document`). |
| [kind](kind.md) | - | Kode klasifikasi voucher hasil transformasi ETL untuk membedakan pembayaran tagihan dari debit LC/SKBDN atau transaksi non-tagihan. |
| [misjoined_since](misjoined_since.md) | - | Timestamp sejak sync mendeteksi pembayaran ini tetap berada di AP bersama jenis lain (berpartner vs tanpa partner) karena tertahan oleh aksi Treasury. |
| [number_payment](number_payment.md) | - | Nomor dokumen pembayaran ERP (`Number Payment`) dari O15. |
| [objects](objects.md) | - | Manager bawaan `ErpPayment` yang menggunakan `GuardedQuerySet`. |
| [partner](partner.md) | - | Relasi opsional ke `ErpPartner` penerima pembayaran di ERP. |
| [payment_date](payment_date.md) | - | Tanggal dokumen diterima di treasury menurut kolom `account_payment.payment_date` ERP. |
| [payment_id](payment_id.md) | - | ID unik `account_payment` di ERP yang menjadi kunci utama pencocokan sync. |
| [posted_on](posted_on.md) | - | Tanggal saat pembayaran berubah menjadi posted menurut log status ERP, atau null bila tidak tersedia. |
| [reissue_of](reissue_of.md) | - | Relasi self-referential opsional ke `ErpPayment` lama yang di-reverse atau dibatalkan dan diterbitkan ulang dengan nomor sama. |
| [rules_digest](rules_digest.md) | - | Digest aturan transformasi ETL yang terakhir menghasilkan nilai `kind` pada baris ini. |
| [state](state.md) | - | Status mentah dokumen `account_payment.state` di ERP atau `GONE`. |
| [vendor_code](vendor_code.md) | - | Relasi opsional ke `VendorErpCode` yang mencatat `receiver_id` pembayaran di ERP. |
| [voucher_no](voucher_no.md) | - | Nomor atau teks voucher pembayaran (`voucher_no`) dari ERP. |
