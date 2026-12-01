# Attributes (Currency)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [latest_conversion](latest_conversion.md) | - | The rate of the latest date; of that date's rates, the one ERP gave (`CurrencyConverter.erp_first`). |
| [latest_value_to_idr](latest_value_to_idr.md) | - | Property yang mengembalikan angka kurs ke IDR dari `latest_conversion`, atau `None` jika belum ada kurs. |
| [objects](objects.md) | - | Manager default `Currency` berbasis `GuardedQuerySet`. |
| [remark](remark.md) | - | TextField opsional catatan atau keterangan tambahan untuk mata uang. |
| [symbol](symbol.md) | - | CharField unik kode simbol mata uang (maksimal 10 karakter). |
