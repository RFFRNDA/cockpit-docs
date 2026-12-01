# Waiting

One row of the attention table, whichever source it came from.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.attention`

```python
class Waiting(key: str, number: str, vendor: str, amount: Decimal | None, currency: str, day: date | None, voucher: str, why: str, action: str, entry_id: int | None, since: datetime | None, batch_id: int | None = None, obligo_id: int | None = None, href: str = '', vendors: tuple[Vendor, Vendor] | None = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action](attributes/action.md) | Teks langkah tindakan yang dianjurkan untuk menyelesaikan baris perhatian ini. |
| [amount](attributes/amount.md) | Nominal pembayaran atau installment terkait dalam mata uang asalnya, atau None jika tidak berlaku. |
| [batch_id](attributes/batch_id.md) | ID `PaymentBatch` terkait untuk baris yang bersumber dari installment dalam proposal disetujui atau tercatat. |
| [currency](attributes/currency.md) | Simbol mata uang untuk `amount`, atau string kosong jika tidak memiliki nominal. |
| [day](attributes/day.md) | Tanggal pembayaran dari dokumen ERP jika tersedia, atau None. |
| [entry_id](attributes/entry_id.md) | ID `APEntry` tujuan tautan halaman AP, atau None jika belum memiliki AP. |
| [href](attributes/href.md) | URL tujuan alternatif ketika baris tidak menautkan ke halaman AP, seperti tautan ke halaman Facility usage. |
| [key](attributes/key.md) | Kunci string unik pengidentifikasi setiap baris di tabel Needs attention. |
| [number](attributes/number.md) | Nomor pembayaran, BTD, dokumen bank, atau label AP yang ditampilkan pada kolom nomor. |
| [obligo_id](attributes/obligo_id.md) | ID `ObligoLine` terkait untuk baris perhatian yang berasal dari daftar Obligo. |
| [since](attributes/since.md) | Timestamp mulai item menunggu perhatian berdasarkan waktu penahanan, perubahan ERP, atau pencatatan daftar. |
| [vendor](attributes/vendor.md) | Nama vendor atau partner penerima yang ditampilkan pada baris tabel perhatian. |
| [vendors](attributes/vendors.md) | Pasangan objek `(Vendor, Vendor)` untuk baris vendor mirip guna menjalankan aksi pengelompokan atau pemisahan. |
| [voucher](attributes/voucher.md) | Teks nomor voucher pembayaran ERP terkait, atau string kosong bila tidak ada. |
| [why](attributes/why.md) | Kalimat alasan mengapa item ini masuk dalam daftar Needs attention. |
