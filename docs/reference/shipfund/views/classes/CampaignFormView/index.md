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
| [izin](attributes/izin.md) | Tuple scope izin kemampuan.CAMPAIGNS yang mensyaratkan hak penyusunan campaign. |
| [judul_halaman](attributes/judul_halaman.md) | Judul bawaan 'New Campaign' untuk template formulir campaign. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/campaign_form.html' yang merender PaketCampaignForm. |

## Methods

| Method | Description |
| :--- | :--- |
| [boleh_status](methods/boleh_status.md) | Status campaign-nya boleh dipilih sendiri di form ini? |
| [get](methods/get.md) | Memeriksa hak sunting melalui _refuse_if_closed lalu merender PaketCampaignForm untuk membuat atau menyunting campaign. |
| [objek](methods/objek.md) | Campaign yang sedang disunting, atau `None` untuk yang baru. |
| [post](methods/post.md) | Memvalidasi hak sunting dan PaketCampaignForm, menetapkan owner saat pembuatan baru, menyimpan campaign beserta skema dan rekening escrow secara atomik, lalu mengarahkan ke halaman detail. |
| [render](methods/render.md) | Mengembalikan TemplateResponse berisi PaketCampaignForm, objek campaign bila sudah ada, flag boleh_ajukan, dan profil investor aktif. |
