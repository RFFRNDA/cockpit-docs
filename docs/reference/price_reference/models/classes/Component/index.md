# Component

One purchasable item, with a summary of the last price paid for it.

## Definition

- **Type:** Class
- **Namespace:** `price_reference.models`
- **Bases:** `models.Model`

```python
class Component
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode internal produk pada ERP atau kode identifikasi komponen manual. |
| [is_manual](attributes/is_manual.md) | Properti boolean yang bernilai True jika `source_table` bernilai `SOURCE_MANUAL`. |
| [last_currency](attributes/last_currency.md) | Kode mata uang dari harga pembelian terakhir yang dirangkum pada komponen. |
| [last_purchase_date](attributes/last_purchase_date.md) | Tanggal pembelian terakhir komponen berdasarkan catatan observasi pembelian. |
| [last_unit_price](attributes/last_unit_price.md) | Harga satuan terakhir yang dibayarkan untuk komponen. |
| [last_uom_name](attributes/last_uom_name.md) | Nama satuan ukur yang digunakan pada kuotasi harga pembelian terakhir. |
| [manual_count](attributes/manual_count.md) | Jumlah observasi harga manual yang dicatat terpisah dari `observation_count`. |
| [name](attributes/name.md) | Nama deskriptif komponen yang dapat dicari di Price Reference. |
| [objects](attributes/objects.md) | Manager model berbasis `GuardedQuerySet` untuk kueri `Component`. |
| [observation_count](attributes/observation_count.md) | Jumlah observasi harga dari riwayat pembelian ERP untuk komponen ini. |
| [refreshed_at](attributes/refreshed_at.md) | Timestamp terakhir kali baris ringkasan `Component` diperbarui. |
| [source_id](attributes/source_id.md) | ID rekaman sumber pada tabel ERP asal, atau null untuk komponen manual. |
| [source_label](attributes/source_label.md) | Properti label asal sumber data komponen berdasarkan `SOURCE_LABELS`. |
| [source_table](attributes/source_table.md) | Penanda tabel asal komponen dengan bawaan `SOURCE_PRODUCT`. |
| [uom_name](attributes/uom_name.md) | Satuan stok standar komponen di gudang atau katalog ERP. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
