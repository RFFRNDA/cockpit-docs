# CampaignFormView

Menerbitkan campaign, atau menyuntingnya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `ButuhIzin`, `View`

```python
class CampaignFormView
```

## Remarks

Bukan `CreateView`/`UpdateView` lagi, dan sebabnya di modelnya: parameter
imbal hasil tinggal di turunan `Scheme`, jadi satu halaman menyimpan dua
baris di dua tabel. `ModelFormMixin` dibangun untuk satu form dan satu
objek; memasang yang kedua di dalamnya berarti menimpa `get_form`,`form_valid`, dan `get_context_data` sekaligus sampai yang tersisa dari
kelas asalnya tinggal namanya. `PaketCampaignForm` yang memegang pasangan
itu, dan view-nya tinggal memanggil `is_valid()` dan `simpan()`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [izin](attributes/izin.md) | - |
| [judul_halaman](attributes/judul_halaman.md) | - |
| [template_name](attributes/template_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [boleh_status](methods/boleh_status.md) | Status campaign-nya boleh dipilih sendiri di form ini? |
| [get](methods/get.md) | - |
| [objek](methods/objek.md) | Campaign yang sedang disunting, atau `None` untuk yang baru. |
| [post](methods/post.md) | - |
| [render](methods/render.md) | - |
