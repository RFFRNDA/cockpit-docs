# InvestmentRound

One tranche of a campaign. CLOSED is read from its investments and adjustments, not stored.

## Definition

- **Type:** Class
- **Namespace:** `investment_marketplace.models`
- **Bases:** `models.Model`

```python
class InvestmentRound
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CLOSED](attributes/CLOSED.md) | Konstanta string `'CLOSED'` yang menandakan target penggalangan dana round telah terpenuhi. |
| [CLOSED_LABEL](attributes/CLOSED_LABEL.md) | Label tampilan terjemahan untuk status `'CLOSED'` yaitu `'Closed'`. |
| [end_date](attributes/end_date.md) | Tanggal berakhirnya round pendanaan. |
| [funding_stage](attributes/funding_stage.md) | Properti yang mengembalikan `'CLOSED'` apabila `raised_amount` mencapai atau melampaui `target_amount`, atau nilai `status` jika belum. |
| [investment_project](attributes/investment_project.md) | Relasi ForeignKey ke `InvestmentProject` pemilik round pendanaan. |
| [raised_amount](attributes/raised_amount.md) | Properti yang menghitung total dana terhimpun pada round dari jumlah `investments` ditambah `funding_adjustments`. |
| [round_name](attributes/round_name.md) | Nama tranche atau round pendanaan. |
| [start_date](attributes/start_date.md) | Tanggal dimulainya round pendanaan. |
| [status](attributes/status.md) | Status round yang tersimpan berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'UPCOMING'. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status tersimpan untuk round pendanaan (`UPCOMING`, `ACTIVE`). |
| [target_amount](attributes/target_amount.md) | Target nominal dana yang ingin dihimpun dalam round ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_funding_stage_display](methods/get_funding_stage_display.md) | Mengembalikan label tampilan stage round (`CLOSED_LABEL` saat `funding_stage` bernilai `CLOSED`, atau label dari `status`). |
