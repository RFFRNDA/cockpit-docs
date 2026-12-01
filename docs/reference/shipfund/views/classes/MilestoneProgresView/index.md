# MilestoneProgresView

Orang produksi memperbarui kemajuan satu tahap, lalu mengajukannya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class MilestoneProgresView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.PROGRESS yang membatasi pelaporan kemajuan milestone oleh tim produksi. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/milestone_progres.html' untuk halaman pelaporan progres milestone. |

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Memuat milestone, memeriksa kelayakan pelaporan campaign melalui _belum_dibangun, lalu merender MilestoneProgresForm. |
| [milestone](methods/milestone.md) | Mengambil objek Milestone beserta select_related campaign berdasarkan pk atau mengembalikan 404. |
| [post](methods/post.md) | Memvalidasi status campaign dan tahap, memproses MilestoneProgresForm, memeriksa syarat pengajuan ke surveyor bila ajukan bernilai '1', lalu menyimpan progres serta mengirim notifikasi bila diajukan. |
| [render](methods/render.md) | Mengembalikan TemplateResponse berisi milestone, campaign, MilestoneProgresForm, DocumentForm, dan flag izin pengelola bukti. |
