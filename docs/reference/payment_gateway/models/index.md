# payment_gateway.models

Model basis data untuk invoice vendor, fasilitas kredit, pembiayaan PO dan invoice, serta transaksi pembayaran Payment Gateway.

## Definition

- **Type:** Module
- **Module:** Payment Gateway
- **Namespace:** `payment_gateway.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CreditFacility](classes/CreditFacility/index.md) | A vendor's credit line. Usage is the approved financing drawn on it and not yet repaid. |
| [Invoice](classes/Invoice/index.md) | Model yang merepresentasikan faktur tagihan vendor terhadap suatu Project. |
| [InvoiceFinance](classes/InvoiceFinance/index.md) | Model pengajuan pembiayaan atas sebuah Invoice menggunakan CreditFacility. |
| [PaymentTransaction](classes/PaymentTransaction/index.md) | Model yang mencatat transaksi pembayaran Payment Gateway beserta metode, referensi unik, dan statusnya. |
| [PurchaseOrderFinance](classes/PurchaseOrderFinance/index.md) | Model pengajuan pembiayaan berbasis Purchase Order (PO) vendor untuk suatu Project. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DRAWING_STATUSES](attributes/DRAWING_STATUSES.md) | Tuple status pembiayaan ('APPROVED', 'DISBURSED') yang dihitung sebagai pemakaian limit fasilitas kredit pada CreditFacility. |
