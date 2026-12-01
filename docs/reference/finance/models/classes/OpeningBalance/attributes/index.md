# Attributes (OpeningBalance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | DecimalField saldo kas awal pada `date` dengan nilai tidak negatif (`>= 0`). |
| [currency](currency.md) | - | ForeignKey (`PROTECT`) ke `Currency` untuk mata uang saldo pembuka. |
| [date](date.md) | - | DateField tanggal mulai berlakunya saldo pembuka ini. |
| [entered_at](entered_at.md) | - | DateTimeField (`auto_now_add=True`) waktu pencatatan saldo pembuka. |
| [entered_by](entered_by.md) | - | ForeignKey opsional (`SET_NULL`, non-editable) ke model user pencatat saldo pembuka. |
| [EXPIRY_BEFORE_DAY](EXPIRY_BEFORE_DAY.md) | - | Konstanta pesan validasi ketika `expiry_date` lebih awal daripada `date`. |
| [expiry_date](expiry_date.md) | - | DateField opsional hari terakhir berlakunya baris saldo ini. |
| [is_idr](is_idr.md) | - | Property boolean yang bernilai `True` jika mata uang saldo ini adalah IDR. |
| [label](label.md) | - | The amount as a reader writes it: `Rp 1.000.000`, `USD 2.500,50`. |
| [order_key](order_key.md) | - | Where the position sits in a list: rupiah first, then by symbol, then the cash nobody named, then by source. |
| [position](position.md) | - | Property yang mengembalikan tuple `(source_id, currency_id)` sebagai kunci posisi saldo via `position_of`. |
| [source](source.md) | - | ForeignKey opsional (`PROTECT`) ke `FundSource` pemilik kas atau `None` jika tanpa sumber. |
| [title](title.md) | - | What the screens call this position when they name one: `Kas BNI USD`, or `USD` for the cash nobody named. |
| [writer](writer.md) | - | Who wrote it, as a name; empty once that account is gone. |
