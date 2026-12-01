# VendorPortalView

TemplateView sekaligus endpoint pengajuan dan penarikan penawaran untuk portal vendor.

## Definition

- **Type:** Class
- **Namespace:** `scm.views`
- **Bases:** `TemplateView`

```python
class VendorPortalView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender oleh `VendorPortalView` (`'scm/vendor_portal.html'`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyusun data proyek aktif, requirement, katalog, vendor, matriks, bid, dan putaran bidding aktif ke context portal vendor. |
| [post](methods/post.md) | Menangani aksi JSON `'submit_bid'` untuk membuat atau memperbarui `VendorBidResponse` serta `'retract_bid'` untuk menghapusnya. |
