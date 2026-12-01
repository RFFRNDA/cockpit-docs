# CampaignDetailView

DetailView untuk menampilkan halaman detail satu campaign beserta simulasi skenario imbal hasil, jadwal, milestone, pencairan, dan dokumennya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `DetailView`

```python
class CampaignDetailView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel konteks 'campaign' yang dikirim ke template detail campaign. |
| [model](attributes/model.md) | Kelas model Campaign yang menjadi sumber data halaman detail. |
| [queryset](attributes/queryset.md) | QuerySet Campaign dengan select_related pada skema dan rekening__bank untuk efisiensi kueri detail. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/detail.html' yang digunakan untuk merender detail campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyiapkan konteks detail meliputi hasil simulasi skenario dan jadwal dari calculations, milestone, pencairan, dokumen sesuai hak baca, pilihan bank, form pembatalan, dan flag izin aksi. |
| [get_object](methods/get_object.md) | Campaign yang diminta, kalau ia memang boleh dibaca dari luar. |
