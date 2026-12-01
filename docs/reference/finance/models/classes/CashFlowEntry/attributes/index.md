# Attributes (CashFlowEntry)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | DecimalField nominal entri arus kas dalam mata uang transaksi dengan nilai minimum lebih besar dari nol. |
| [amount_display](amount_display.md) | - | Property yang memformat tampilan nominal entri beserta nilai ekuivalen IDR dalam kurung untuk valuta asing. |
| [amount_in_idr](amount_in_idr.md) | - | Property yang mengonversi `amount` ke IDR menggunakan kurs pada `date`, fallback ke kurs terbaru, atau nilai asal jika tidak ada kurs. |
| [category](category.md) | - | CharField opsional kategori arus kas seperti operasi, pendanaan, atau investasi. |
| [converter_on_date](converter_on_date.md) | - | Property yang mengambil `CurrencyConverter` yang berlaku untuk `currency` pada `date`, atau `None` bila salah satunya kosong. |
| [cost_centre](cost_centre.md) | - | ForeignKey wajib (`PROTECT`) ke `CenterData` sebagai cost center yang membelanjakan dana. |
| [cost_project](cost_project.md) | - | ForeignKey opsional (`PROTECT`) ke `Project` untuk proyek pada sisi pengeluaran entri. |
| [currency](currency.md) | - | ForeignKey opsional (`SET_NULL`) ke `Currency` untuk mata uang nominal entri. |
| [date](date.md) | - | DateField tanggal pencatatan atau jadwal transaksi arus kas. |
| [description](description.md) | - | CharField opsional keterangan tambahan transaksi seperti nomor invoice atau batch. |
| [detail](detail.md) | - | CharField uraian utama atau pihak lawan transaksi pada entri arus kas. |
| [entry_type](entry_type.md) | - | CharField pilihan (`Inflow` atau `Outflow`) yang menyatakan arah aliran kas masuk atau keluar. |
| [ENTRY_TYPE_CHOICES](ENTRY_TYPE_CHOICES.md) | - | Daftar tuple pilihan `(kode, label)` untuk tipe aliran kas masuk dan keluar. |
| [is_actual](is_actual.md) | - | BooleanField penanda apakah entri merupakan realisasi aktual (`True`) atau proyeksi rencana (`False`). |
| [kind](kind.md) | - | ForeignKey opsional (`PROTECT`) ke `CashFlowKind` untuk jenis pergerakan kas khusus di luar arus kas biasa. |
| [number_payment](number_payment.md) | - | CharField opsional nomor referensi pembayaran ERP (`account_payment.number_payment`) dengan default string kosong. |
| [objects](objects.md) | - | Manager default `CashFlowEntry` berbasis `GuardedQuerySet`. |
| [revenue_centre](revenue_centre.md) | - | ForeignKey wajib (`PROTECT`) ke `CenterData` sebagai revenue center sumber dana entri. |
| [revenue_project](revenue_project.md) | - | ForeignKey opsional (`PROTECT`) ke `Project` untuk proyek pada sisi penerimaan entri. |
| [status](status.md) | - | CharField status transaksi arus kas seperti `Confirmed`, `Processing`, atau `Scheduled`. |
| [updated_at](updated_at.md) | - | DateTimeField nullable (`auto_now=True`) yang mencatat waktu perubahan terakhir entri. |
