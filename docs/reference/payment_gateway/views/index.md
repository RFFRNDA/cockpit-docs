# payment_gateway.views

View dan helper untuk dashboard Payment Gateway, pengajuan invoice, pengajuan pembiayaan PO, dan persetujuan pembiayaan.

## Definition

- **Type:** Module
- **Module:** Payment Gateway
- **Namespace:** `payment_gateway.views`

## Classes

| Class | Description |
| :--- | :--- |
| [ApproveFinanceView](classes/ApproveFinanceView/index.md) | Approve a financing request. Its approved amount counts against its facility's`used_amount` through the `credit_facility` FK, so a request without one is refused. |
| [PaymentsDashboardView](classes/PaymentsDashboardView/index.md) | TemplateView untuk menampilkan dashboard Payment Gateway yang merangkum transaksi, invoice, fasilitas kredit, pembiayaan, dan proyek. |
| [RequestPoFinanceView](classes/RequestPoFinanceView/index.md) | View untuk memproses permintaan pengajuan pembiayaan Purchase Order baru oleh vendor. |
| [SubmitInvoiceView](classes/SubmitInvoiceView/index.md) | View untuk memproses pengiriman invoice baru dari vendor ke galangan. |

## Functions

| Function | Description |
| :--- | :--- |
| [random_date_offset](functions/random_date_offset.md) | Menghitung objek tanggal dengan menambahkan selisih hari days_offset terhadap tanggal hari ini. |
