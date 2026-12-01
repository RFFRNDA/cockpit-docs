# HeldErpPayment

An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class HeldErpPayment
```

## Remarks

It has no `ErpPayment` (that row is the reason an AP exists), so nothing else says it is waiting. A row exists
exactly while the payment is held: `APEntryLoader._record_holds` writes it when a run holds the payment back and
removes it when a run reads the payment and files or drops it. The columns are what Treasury needs to find the
payment in ERP; ERP stays the record.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal pembayaran ERP yang ditahan sebelum masuk ke ledger AP. |
| [counted_with](attributes/counted_with.md) | Relasi many-to-many ke `ErpPayment` lain di ledger yang ikut dihitung saat penahanan karena melebihi sisa tagihan. |
| [currency_symbol](attributes/currency_symbol.md) | Simbol mata uang pembayaran ERP yang ditahan. |
| [document_holders](attributes/document_holders.md) | Relasi many-to-many ke `APEntry` yang sama-sama memegang dokumen LC/SKBDN saat penahanan `HOLD_DOCUMENT_TWICE`. |
| [first_seen](attributes/first_seen.md) | Timestamp pertama kali sync menahan pembayaran ini. |
| [number_payment](attributes/number_payment.md) | Nomor pembayaran ERP yang sedang ditahan. |
| [objects](attributes/objects.md) | Manager bawaan `HeldErpPayment` yang menggunakan `GuardedQuerySet`. |
| [partner_name](attributes/partner_name.md) | Nama partner penerima dari ERP untuk identifikasi baris pada halaman Needs attention. |
| [payment_date](attributes/payment_date.md) | Tanggal penerimaan pembayaran dari ERP. |
| [payment_id](attributes/payment_id.md) | ID unik `account_payment` di ERP yang ditahan oleh sync. |
| [reason](attributes/reason.md) | Kode alasan penahanan pembayaran (`HOLD_NO_INSTRUMENT`, `HOLD_NO_NUMBER`, `HOLD_DOCUMENT_TWICE`, `HOLD_OVER_THE_BILL`, atau `HOLD_REMAINDER`). |
| [voucher_no](attributes/voucher_no.md) | Salinan teks voucher pembayaran ERP (maksimal 255 karakter) sebagai acuan perbaikan. |
| [waits_for](attributes/waits_for.md) | Nomor pembayaran remainder induk yang ditunggu penyelesaiannya pada penahanan bertipe `HOLD_REMAINDER`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `HeldErpPayment` untuk pengurutan kronologis dan constraint nilai `reason` yang valid. |
