# FacilityUsageDocument

One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class FacilityUsageDocument
```

## Remarks

A document is not a row of the sheet: it takes several rows there, one for each stage of its UPAS (`UpasStage`),
and is read once per upload, so it is no `InstrumentTerms`, which is one row per AP. `number` stays as the sheet
writes it; documents are matched by `document_key` of it. Only the number and the product must be there: whoever
reads the list sees what the rest leaves empty. `amount` is in the currency of the list's facility. The vendor is
left empty for a guarantee, whose receiver reads as a customer.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal dokumen dalam mata uang fasilitas milik daftar penggunaan terkait. |
| [expires_on](attributes/expires_on.md) | Tanggal jatuh tempo atau berakhirnya dokumen menurut rekap bank. |
| [instrument](attributes/instrument.md) | Relasi ke `PaymentInstrument` untuk jenis produk dokumen seperti SKBDN atau Bank Garansi. |
| [issued_on](attributes/issued_on.md) | Tanggal penerbitan dokumen menurut rekap bank. |
| [note](attributes/note.md) | Keterangan tambahan dokumen dari file rekap bank. |
| [number](attributes/number.md) | Nomor dokumen SKBDN atau garansi bank persis seperti tertulis di sheet rekap. |
| [project](attributes/project.md) | Relasi opsional ke `Project` yang disebut pada baris dokumen rekap bank. |
| [term_days](attributes/term_days.md) | Days from issue to expiry, or None while either is empty. Counted when asked, never stored. |
| [upas_status](attributes/upas_status.md) | Relasi opsional ke `InstrumentStatus` yang menyimpan Status UPAS dokumen di rekap bank. |
| [usage_list](attributes/usage_list.md) | Relasi foreign key ke `FacilityUsageList` yang memuat dokumen ini. |
| [vendor](attributes/vendor.md) | Relasi opsional ke `Vendor` penerima manfaat dokumen (kosong untuk garansi bank). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `FacilityUsageDocument` untuk urutan `pk` serta constraint nomor non-kosong dan nominal non-negatif. |
