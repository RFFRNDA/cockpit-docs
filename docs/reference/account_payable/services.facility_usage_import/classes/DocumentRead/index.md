# DocumentRead

A document as its rows say it: the cells of its block, the stages of every row of it, and where it first stands.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.facility_usage_import`

```python
class DocumentRead(number: str, product: str, beneficiary: str, project_code: str, amount: Decimal | None, issued_on: datetime.date | None, expires_on: datetime.date | None, note: str, upas_status: str, where: tuple, stages: list = list())
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal dokumen yang dibaca dari kolom Nominal pada blok dokumen rekap bank. |
| [beneficiary](attributes/beneficiary.md) | Teks nama penerima manfaat dokumen dari kolom `Nama Beneficiary`. |
| [expires_on](attributes/expires_on.md) | Tanggal jatuh tempo dokumen dari kolom `Tanggal Jatuh Tempo`. |
| [issued_on](attributes/issued_on.md) | Tanggal terbit dokumen dari kolom `Tanggal Terbit`. |
| [key](attributes/key.md) | Properti yang mengembalikan pasangan `(product, document_key(number))` sebagai identitas unik dokumen dalam satu impor. |
| [note](attributes/note.md) | Teks keterangan dokumen dari kolom `Keterangan`. |
| [number](attributes/number.md) | Nomor dokumen SKBDN atau garansi bank dari kolom `No SKBDN / BG`. |
| [product](attributes/product.md) | Nama produk instrumen dalam bentuk kanonik (`PaymentInstrument.canonical`) dari kolom `Produk`. |
| [project_code](attributes/project_code.md) | Teks kode proyek dari kolom `Proyek`. |
| [SAME](attributes/SAME.md) | Pemetaan atribut `DocumentRead` ke nama kolom header untuk memeriksa konsistensi nilai antarbaris satu dokumen. |
| [stages](attributes/stages.md) | Daftar objek `StageRead` yang terkumpul dari setiap baris tahap UPAS milik dokumen ini. |
| [upas_status](attributes/upas_status.md) | Teks status UPAS dokumen dari kolom `Status UPAS`. |
| [where](attributes/where.md) | Tuple `(sheet_title, row)` lokasi baris pertama dokumen ini ditemukan pada file Excel. |
