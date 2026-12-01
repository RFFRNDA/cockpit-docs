# CampaignReviewView

Admin menyetujui atau menolak satu campaign.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class CampaignReviewView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.REVIEW yang membatasi peninjauan campaign hanya untuk meja review. |

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memvalidasi status REVIEW dan ReviewCampaignForm, menolak persetujuan bila tanggal tutup sudah lewat, menyimpan keputusan AKTIF atau DITOLAK beserta jejak peninjau, lalu mengirim notifikasi. |
