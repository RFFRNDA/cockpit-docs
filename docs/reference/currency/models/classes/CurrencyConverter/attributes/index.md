# Attributes (CurrencyConverter)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [currency](currency.md) | - | ForeignKey (`CASCADE`) ke `Currency` pemilik catatan nilai tukar ini. |
| [date](date.md) | - | DateField tanggal berlakunya nilai kurs terhadap IDR. |
| [LIMIT](LIMIT.md) | - | Batas atas eksklusif (`Decimal(10) ** 11`) bagi nilai kurs yang dapat disimpan pada `value_to_idr`. |
| [objects](objects.md) | - | Manager default `CurrencyConverter` berbasis `GuardedQuerySet`. |
| [QUANTUM](QUANTUM.md) | - | Konstanta presisi empat angka desimal (`Decimal('0.0001')`) untuk pembulatan kurs `storable`. |
| [value_to_idr](value_to_idr.md) | - | DecimalField nilai tukar 1 unit mata uang ke IDR (`max_digits=15`, `decimal_places=4`). |
