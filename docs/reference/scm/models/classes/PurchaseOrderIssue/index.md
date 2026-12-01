# PurchaseOrderIssue

Issuance of formal Purchase Order based on the approved price deal.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class PurchaseOrderIssue
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Timestamp waktu dibuatnya catatan penerbitan PO. |
| [issued_date](attributes/issued_date.md) | Tanggal diterbitkannya dokumen PO resmi. |
| [po_document_ref](attributes/po_document_ref.md) | Path atau referensi berkas PDF PO yang telah dihasilkan. |
| [po_number](attributes/po_number.md) | Nomor unik Purchase Order sebagai referensi transaksi. |
| [price_deal](attributes/price_deal.md) | Relasi OneToOneField ke `PriceDeal` yang menjadi dasar penerbitan PO. |
| [status](attributes/status.md) | Status penerbitan PO dengan pilihan `'DRAFT'`, `'ISSUED'`, atau `'ACKNOWLEDGED'`. |
| [terms_and_conditions](attributes/terms_and_conditions.md) | Teks syarat dan ketentuan yang dicantumkan pada Purchase Order. |
| [updated_at](attributes/updated_at.md) | Timestamp pembaruan terakhir catatan `PurchaseOrderIssue`. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menyimpan PO, mengubah status kebutuhan proyek menjadi `'PO_ISSUED'`, dan memicu hook financing partner saat berstatus `'ISSUED'` atau `'ACKNOWLEDGED'`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
