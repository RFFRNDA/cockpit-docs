# PurchaseObservation

One price that was actually paid, on one purchase order line.

## Definition

- **Type:** Class
- **Namespace:** `price_reference.models`
- **Bases:** `models.Model`

```python
class PurchaseObservation
```

## Remarks

Everything here is reported next to the number on screen. The unit of
measure is not decoration: a purchase order may be priced per metre while
the item is stocked per roll, and the two figures are not comparable.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [component](attributes/component.md) | Relasi ForeignKey ke `Component` pemilik observasi harga ini. |
| [currency](attributes/currency.md) | Kode mata uang untuk harga satuan pada observasi pembelian atau kuotasi. |
| [entered_at](attributes/entered_at.md) | Timestamp kapan entri harga manual dimasukkan oleh pengguna. |
| [entered_by](attributes/entered_by.md) | Relasi ForeignKey opsional ke pengguna yang menginput harga manual. |
| [is_manual](attributes/is_manual.md) | Properti boolean yang bernilai True jika `source_table` bernilai `SOURCE_MANUAL`. |
| [note](attributes/note.md) | Keterangan sumber angka harga manual seperti nomor kuotasi, email, atau telepon. |
| [objects](attributes/objects.md) | Manager model berbasis `GuardedQuerySet` untuk kueri `PurchaseObservation`. |
| [order_date](attributes/order_date.md) | Tanggal Purchase Order atau tanggal kuotasi harga. |
| [order_ref](attributes/order_ref.md) | Nomor referensi Purchase Order di ERP atau referensi kuotasi manual. |
| [order_state](attributes/order_state.md) | Status Purchase Order pada ERP untuk observasi harga pembelian. |
| [quantity](attributes/quantity.md) | Kuantitas komponen yang dibeli atau dikutip pada observasi harga. |
| [source_id](attributes/source_id.md) | ID baris sumber pada ERP, atau null untuk observasi harga manual. |
| [source_label](attributes/source_label.md) | Properti label asal sumber observasi berdasarkan `SOURCE_LABELS`. |
| [source_table](attributes/source_table.md) | Penanda tabel asal observasi harga dengan bawaan `SOURCE_PURCHASE_ORDER_LINE`. |
| [unit_price](attributes/unit_price.md) | Nilai harga satuan hingga 20 digit dengan 4 angka desimal. |
| [uom_name](attributes/uom_name.md) | Nama satuan ukur yang digunakan pada harga satuan observasi ini. |
| [vendor_name](attributes/vendor_name.md) | Nama vendor pada baris pembelian atau kuotasi harga terkait. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
