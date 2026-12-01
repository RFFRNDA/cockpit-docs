# DocumentApproval

Model catatan persetujuan atau penolakan terhadap sebuah InvestmentDocument.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class DocumentApproval
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved_at](attributes/approved_at.md) | Waktu pencatatan proses persetujuan dokumen secara otomatis. |
| [approved_by](attributes/approved_by.md) | Relasi ForeignKey opsional ke akun pengguna yang menyetujui atau menolak dokumen. |
| [comments](attributes/comments.md) | Komentar atau catatan opsional dari peninjau atas dokumen. |
| [document](attributes/document.md) | Relasi ForeignKey ke InvestmentDocument yang ditinjau. |
| [status](attributes/status.md) | Status keputusan persetujuan dokumen sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status persetujuan dokumen yaitu PENDING, APPROVED, dan REJECTED. |
