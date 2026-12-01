# ErpPayment

One ERP payment document (`account_payment`, treasury's O15) behind an AP.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ErpPayment
```

## Remarks

Treasury pays part of a payment by creating a new one for the part paid (a
termin, with its own `number_payment`, posted soon after) while the
original stays a draft and shrinks to the remainder. All stay one payable,
so an AP holds every piece here and its `amount` is their sum. State,
voucher, kind and number describe the piece, not the payable, which is why
they live here.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [also_pays](attributes/also_pays.md) | Relasi many-to-many ke `Installment` tambahan milik AP yang ikut dibayar oleh kelebihan nominal pembayaran berstatus posted. |
| [amount](attributes/amount.md) | Nominal dokumen pembayaran ERP dalam mata uang `APEntry` terkait. |
| [badge](attributes/badge.md) | `(label, tone)` of this payment's state for the pages; tone '' is neutral. |
| [check_no](attributes/check_no.md) | Teks bebas kolom Check No (`account_move.ref`) dari ERP yang dapat memuat nomor BTD/VER atau tanggal jatuh tempo. |
| [entry](attributes/entry.md) | Relasi foreign key ke `APEntry` induk tempat pembayaran ERP ini dikelompokkan. |
| [erp_changed_at](attributes/erp_changed_at.md) | Timestamp `write_date` terbaru antara pembayaran dan jurnalnya di ERP saat terakhir disinkronkan. |
| [installment](attributes/installment.md) | Relasi opsional ke `Installment` utama yang direalisasikan oleh pembayaran ini. |
| [installment_link](attributes/installment_link.md) | Penanda mekanisme tautan installment (`auto`, `hand`, `released`, atau `legacy`). |
| [is_paid](attributes/is_paid.md) | Properti boolean yang bernilai benar ketika `state` pembayaran ini berstatus `PAID_STATE`. |
| [joined_via](attributes/joined_via.md) | Kode penanda alasan penggabungan pembayaran ke AP oleh sync (`created`, `reissue`, `bill`, `notes`, atau `document`). |
| [kind](attributes/kind.md) | Kode klasifikasi voucher hasil transformasi ETL untuk membedakan pembayaran tagihan dari debit LC/SKBDN atau transaksi non-tagihan. |
| [misjoined_since](attributes/misjoined_since.md) | Timestamp sejak sync mendeteksi pembayaran ini tetap berada di AP bersama jenis lain (berpartner vs tanpa partner) karena tertahan oleh aksi Treasury. |
| [number_payment](attributes/number_payment.md) | Nomor dokumen pembayaran ERP (`Number Payment`) dari O15. |
| [objects](attributes/objects.md) | Manager bawaan `ErpPayment` yang menggunakan `GuardedQuerySet`. |
| [partner](attributes/partner.md) | Relasi opsional ke `ErpPartner` penerima pembayaran di ERP. |
| [payment_date](attributes/payment_date.md) | Tanggal dokumen diterima di treasury menurut kolom `account_payment.payment_date` ERP. |
| [payment_id](attributes/payment_id.md) | ID unik `account_payment` di ERP yang menjadi kunci utama pencocokan sync. |
| [posted_on](attributes/posted_on.md) | Tanggal saat pembayaran berubah menjadi posted menurut log status ERP, atau null bila tidak tersedia. |
| [reissue_of](attributes/reissue_of.md) | Relasi self-referential opsional ke `ErpPayment` lama yang di-reverse atau dibatalkan dan diterbitkan ulang dengan nomor sama. |
| [rules_digest](attributes/rules_digest.md) | Digest aturan transformasi ETL yang terakhir menghasilkan nilai `kind` pada baris ini. |
| [state](attributes/state.md) | Status mentah dokumen `account_payment.state` di ERP atau `GONE`. |
| [vendor_code](attributes/vendor_code.md) | Relasi opsional ke `VendorErpCode` yang mencatat `receiver_id` pembayaran di ERP. |
| [voucher_no](attributes/voucher_no.md) | Nomor atau teks voucher pembayaran (`voucher_no`) dari ERP. |

## Methods

| Method | Description |
| :--- | :--- |
| [amount_idr_from](methods/amount_idr_from.md) | `amount` in IDR at the AP's own day (`APEntry.amount_idr_from`), so a payment of the whole AP matches its figure. |
| [badge_for](methods/badge_for.md) | `badge` of a state value, for totals grouped by state that hold no payment. |
| [clean](methods/clean.md) | The installment paid is one of this payment's own AP. |
| [link_installment](methods/link_installment.md) | Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand. |
| [link_to_installment](methods/link_to_installment.md) | Treasury ties this payment to `installment` of the same AP, whatever the two amounts are. |
| [stands_out_in](methods/stands_out_in.md) | Whether this payment's state is worth a badge on a line of a proposal in `batch_status`. |
| [treasury_kept](methods/treasury_kept.md) | `{ERP id: KEPT_*}` for the `payments` Treasury made something of, which the sync keeps where they are. |
| [unlink_installment](methods/unlink_installment.md) | Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `ErpPayment` untuk urutan default `payment_id` dan constraint konsistensi `installment_link`. |
