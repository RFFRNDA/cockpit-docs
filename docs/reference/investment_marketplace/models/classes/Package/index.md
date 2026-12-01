# Package

A cost line of a campaign. Its status is read from the milestone payments linked to it.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class Package
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost](attributes/cost.md) | Estimasi nilai biaya komponen atau paket pekerjaan pada campaign. |
| [description](attributes/description.md) | Penjelasan teks opsional mengenai rincian package biaya. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` pemilik package. |
| [name](attributes/name.md) | Nama package atau komponen biaya dalam campaign. |
| [status](attributes/status.md) | DISBURSED once a linked milestone is paid out, ALLOCATED while one is approved. |
| [STATUS_LABELS](attributes/STATUS_LABELS.md) | Peta label tampilan terjemahan untuk setiap nilai `status` pada package (`PENDING`, `ALLOCATED`, `DISBURSED`). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_status_display](methods/get_status_display.md) | Mengembalikan label tampilan terjemahan dari `STATUS_LABELS` sesuai properti `status` package. |
