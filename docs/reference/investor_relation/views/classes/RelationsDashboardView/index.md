# RelationsDashboardView

TemplateView untuk menampilkan dashboard Investor Relation beserta pengumuman, rapat, proposal voting, tanya-jawab, dan Digital Data Room.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.views`
- **Bases:** `TemplateView`

```python
class RelationsDashboardView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML 'investor_relation/dashboard.html' yang dirender untuk halaman dashboard Investor Relation. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menyusun konteks template berisi Announcement, Meeting, VotingProposal dengan rekap suara, FAQ, InvestorQuestion beserta balasannya, dan dokumen Data Room per kategori. |
