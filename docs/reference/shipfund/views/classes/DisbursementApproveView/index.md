# DisbursementApproveView

Admin menyetujui satu pengajuan pencairan.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class DisbursementApproveView
```

## Remarks

Ini langkah yang sebelumnya tidak ada, dan yang hilang bersamanya mata
kedua: `DisbursementCreateView` dan `DisburseView` dua-duanya dipegang
penyusun campaign, jadi orang yang sama mengajukan pencairan dan menekan
tombol yang mengirimkannya ke kustodian. Uang investor keluar dari escrow atas
keputusan satu orang, dan status `DISETUJUI` yang sudah terdaftar di`Disbursement.STATUS_CHOICES` tidak pernah disetel siapa pun.

Its counterpart is `DisbursementRejectView`. The owner can edit a request
until it is approved (`DisbursementUpdateView`), so what gets approved must
be the amount the admin actually read: the queue posts back the amount it
showed, and the status only moves through an UPDATE conditioned on that
same status and amount.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.DISBURSEMENT_APPROVE yang membatasi persetujuan pencairan. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memverifikasi status DIAJUKAN, kesesuaian nominal yang dilihat peninjau, verifikasi milestone, dan keaktifan campaign sebelum memperbarui status pencairan ke DISETUJUI secara bersyarat dan mengirim notifikasi. |
