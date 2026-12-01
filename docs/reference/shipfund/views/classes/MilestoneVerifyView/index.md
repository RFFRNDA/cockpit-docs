# MilestoneVerifyView

Surveyor memeriksa satu tahap, lalu meloloskan atau menolaknya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class MilestoneVerifyView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.VERIFICATION yang membatasi pemeriksaan milestone hanya untuk surveyor. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/milestone_verify.html' untuk halaman verifikasi milestone oleh surveyor. |

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Memeriksa apakah tahap berstatus siap periksa lewat _belum_diajukan lalu merender MilestoneVerifikasiForm kosong. |
| [milestone](methods/milestone.md) | Mengambil objek Milestone beserta select_related campaign dan prefetch_related dokumen berdasarkan pk. |
| [post](methods/post.md) | Memeriksa status pengajuan milestone, memvalidasi MilestoneVerifikasiForm sesuai keputusan lulus atau tolak, menyimpan status TERVERIFIKASI atau DITOLAK beserta jejak surveyor, lalu mengirim notifikasi. |
| [render](methods/render.md) | Mengembalikan TemplateResponse berisi milestone, campaign, form verifikasi, DocumentForm, daftar bukti, dan flag may_upload_report. |
