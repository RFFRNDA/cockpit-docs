# Attributes (ErpChangesApplied)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [recorded](recorded.md) | `PaymentBatch \| None` | Instance `PaymentBatch` tercatat yang dibuat untuk menampung baris yang sudah dibayar di ERP, atau None bila tidak ada. |
| [recorded_count](recorded_count.md) | `int` | Jumlah baris draft yang sudah dibayar di ERP dan dipindahkan ke batch tercatat. |
| [removed_count](removed_count.md) | `int` | Jumlah baris draft yang pembayarannya dibatalkan di ERP sehingga dikeluarkan dari draft. |
