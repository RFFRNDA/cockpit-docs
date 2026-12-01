# UploadDocumentView

View untuk memproses pengunggahan dokumen investasi ke Digital Data Room beserta ringkasan AI simulasi dan jejak audit.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.views`
- **Bases:** `View`

```python
class UploadDocumentView
```

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi isian wajib dan berkas unggahan dengan validate_document, membuat InvestmentDocument dengan ringkasan AI simulasi, lalu mencatat entri UPLOAD di DocumentAuditTrail. |
