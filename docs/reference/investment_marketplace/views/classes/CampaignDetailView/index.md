# CampaignDetailView

DetailView yang menampilkan rincian satu campaign `InvestmentProject` beserta round, package, Escrow, penilaian risiko, saran AI, dan tanya jawab.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.views`
- **Bases:** `DetailView`

```python
class CampaignDetailView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [context_object_name](attributes/context_object_name.md) | Nama variabel context template untuk objek campaign, yaitu `'campaign'`. |
| [model](attributes/model.md) | Model Django yang digunakan oleh view ini, yaitu `InvestmentProject`. |
| [template_name](attributes/template_name.md) | Path template HTML yang dirender untuk halaman detail campaign. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Memuat data `rounds`, `packages`, `escrow`, `risk_assessment` terbaru, `ai_suggestions`, `qa_list`, serta informasi investor simulasi ke context template. |
