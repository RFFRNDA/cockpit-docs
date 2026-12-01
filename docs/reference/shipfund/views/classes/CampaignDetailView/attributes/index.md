# Attributes (CampaignDetailView)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [context_object_name](context_object_name.md) | - | Nama variabel konteks 'campaign' yang dikirim ke template detail campaign. |
| [model](model.md) | - | Kelas model Campaign yang menjadi sumber data halaman detail. |
| [queryset](queryset.md) | - | QuerySet Campaign dengan select_related pada skema dan rekening__bank untuk efisiensi kueri detail. |
| [template_name](template_name.md) | - | Path template HTML 'shipfund/detail.html' yang digunakan untuk merender detail campaign. |
