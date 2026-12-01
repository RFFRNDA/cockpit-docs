# CustomsDeclaration

Customs Clearance Model (Module 6).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class CustomsDeclaration
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [duty](attributes/duty.md) | Nilai bea masuk kepabeanan dalam satuan USD. |
| [filing_id](attributes/filing_id.md) | Nomor pengajuan PIB unik untuk deklarasi kepabeanan. |
| [is_paid](attributes/is_paid.md) | Penanda boolean apakah kewajiban pajak impor telah dilunasi. |
| [po](attributes/po.md) | Relasi ForeignKey ke `PurchaseOrder` pemilik deklarasi kepabeanan. |
| [sppb](attributes/sppb.md) | Referensi dokumen atau status pelepasan SPPB kepabeanan. |
| [status](attributes/status.md) | Status pemrosesan deklarasi kepabeanan saat ini. |
| [vat](attributes/vat.md) | Nilai pajak pertambahan nilai impor dalam satuan USD. |
