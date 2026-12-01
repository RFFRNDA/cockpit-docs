# DocumentAuditTrail

Model log jejak audit aktivitas pengguna terhadap InvestmentDocument di Digital Data Room.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class DocumentAuditTrail
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action](attributes/action.md) | Jenis tindakan yang dilakukan terhadap dokumen sesuai pilihan pada ACTION_CHOICES. |
| [ACTION_CHOICES](attributes/ACTION_CHOICES.md) | Daftar pilihan jenis aksi audit dokumen meliputi UPLOAD, VERSION_UPLOAD, VIEW, APPROVE, dan REJECT. |
| [details](attributes/details.md) | Keterangan singkat opsional mengenai detail aktivitas audit. |
| [document](attributes/document.md) | Relasi ForeignKey ke InvestmentDocument yang dikenai aktivitas audit. |
| [timestamp](attributes/timestamp.md) | Waktu terjadinya aktivitas audit yang dicatat otomatis. |
| [user](attributes/user.md) | Relasi ForeignKey opsional ke akun pengguna yang melakukan aktivitas audit. |
