# PurchaseOrderIssueDetailView

View untuk melengkapi dan menerbitkan dokumen `PurchaseOrderIssue`.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `View`

```python
class PurchaseOrderIssueDetailView
```

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Menampilkan `PurchaseOrderIssueForm` untuk objek PO terkait pada template `scm/po_issue.html`. |
| [post](methods/post.md) | Menyimpan `PurchaseOrderIssueForm` dan memicu `generate_po_pdf` jika status PO adalah `'ISSUED'` atau `'ACKNOWLEDGED'`. |
