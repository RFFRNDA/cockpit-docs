# Classes (payment_gateway.views)

| Class | Description |
| :--- | :--- |
| [ApproveFinanceView](ApproveFinanceView/index.md) | Approve a financing request. Its approved amount counts against its facility's`used_amount` through the `credit_facility` FK, so a request without one is refused. |
| [PaymentsDashboardView](PaymentsDashboardView/index.md) | TemplateView untuk menampilkan dashboard Payment Gateway yang merangkum transaksi, invoice, fasilitas kredit, pembiayaan, dan proyek. |
| [RequestPoFinanceView](RequestPoFinanceView/index.md) | View untuk memproses permintaan pengajuan pembiayaan Purchase Order baru oleh vendor. |
| [SubmitInvoiceView](SubmitInvoiceView/index.md) | View untuk memproses pengiriman invoice baru dari vendor ke galangan. |
