# Attributes (InvestmentRound)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [CLOSED](CLOSED.md) | - | Konstanta string `'CLOSED'` yang menandakan target penggalangan dana round telah terpenuhi. |
| [CLOSED_LABEL](CLOSED_LABEL.md) | - | Label tampilan terjemahan untuk status `'CLOSED'` yaitu `'Closed'`. |
| [end_date](end_date.md) | - | Tanggal berakhirnya round pendanaan. |
| [funding_stage](funding_stage.md) | - | Properti yang mengembalikan `'CLOSED'` apabila `raised_amount` mencapai atau melampaui `target_amount`, atau nilai `status` jika belum. |
| [investment_project](investment_project.md) | - | Relasi ForeignKey ke `InvestmentProject` pemilik round pendanaan. |
| [raised_amount](raised_amount.md) | - | Properti yang menghitung total dana terhimpun pada round dari jumlah `investments` ditambah `funding_adjustments`. |
| [round_name](round_name.md) | - | Nama tranche atau round pendanaan. |
| [start_date](start_date.md) | - | Tanggal dimulainya round pendanaan. |
| [status](status.md) | - | Status round yang tersimpan berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'UPCOMING'. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status tersimpan untuk round pendanaan (`UPCOMING`, `ACTIVE`). |
| [target_amount](target_amount.md) | - | Target nominal dana yang ingin dihimpun dalam round ini. |
