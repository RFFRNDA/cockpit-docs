# Attributes (PurchaseOrderIssue)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Timestamp waktu dibuatnya catatan penerbitan PO. |
| [issued_date](issued_date.md) | - | Tanggal diterbitkannya dokumen PO resmi. |
| [po_document_ref](po_document_ref.md) | - | Path atau referensi berkas PDF PO yang telah dihasilkan. |
| [po_number](po_number.md) | - | Nomor unik Purchase Order sebagai referensi transaksi. |
| [price_deal](price_deal.md) | - | Relasi OneToOneField ke `PriceDeal` yang menjadi dasar penerbitan PO. |
| [status](status.md) | - | Status penerbitan PO dengan pilihan `'DRAFT'`, `'ISSUED'`, atau `'ACKNOWLEDGED'`. |
| [terms_and_conditions](terms_and_conditions.md) | - | Teks syarat dan ketentuan yang dicantumkan pada Purchase Order. |
| [updated_at](updated_at.md) | - | Timestamp pembaruan terakhir catatan `PurchaseOrderIssue`. |
