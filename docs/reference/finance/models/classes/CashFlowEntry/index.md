# CashFlowEntry

Model satu entri arus kas aktual maupun rencana beserta pasangan center, proyek, mata uang, dan konversinya ke IDR.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class CashFlowEntry
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | DecimalField nominal entri arus kas dalam mata uang transaksi dengan nilai minimum lebih besar dari nol. |
| [amount_display](attributes/amount_display.md) | Property yang memformat tampilan nominal entri beserta nilai ekuivalen IDR dalam kurung untuk valuta asing. |
| [amount_in_idr](attributes/amount_in_idr.md) | Property yang mengonversi `amount` ke IDR menggunakan kurs pada `date`, fallback ke kurs terbaru, atau nilai asal jika tidak ada kurs. |
| [category](attributes/category.md) | CharField opsional kategori arus kas seperti operasi, pendanaan, atau investasi. |
| [converter_on_date](attributes/converter_on_date.md) | Property yang mengambil `CurrencyConverter` yang berlaku untuk `currency` pada `date`, atau `None` bila salah satunya kosong. |
| [cost_centre](attributes/cost_centre.md) | ForeignKey wajib (`PROTECT`) ke `CenterData` sebagai cost center yang membelanjakan dana. |
| [cost_project](attributes/cost_project.md) | ForeignKey opsional (`PROTECT`) ke `Project` untuk proyek pada sisi pengeluaran entri. |
| [currency](attributes/currency.md) | ForeignKey opsional (`SET_NULL`) ke `Currency` untuk mata uang nominal entri. |
| [date](attributes/date.md) | DateField tanggal pencatatan atau jadwal transaksi arus kas. |
| [description](attributes/description.md) | CharField opsional keterangan tambahan transaksi seperti nomor invoice atau batch. |
| [detail](attributes/detail.md) | CharField uraian utama atau pihak lawan transaksi pada entri arus kas. |
| [entry_type](attributes/entry_type.md) | CharField pilihan (`Inflow` atau `Outflow`) yang menyatakan arah aliran kas masuk atau keluar. |
| [ENTRY_TYPE_CHOICES](attributes/ENTRY_TYPE_CHOICES.md) | Daftar tuple pilihan `(kode, label)` untuk tipe aliran kas masuk dan keluar. |
| [is_actual](attributes/is_actual.md) | BooleanField penanda apakah entri merupakan realisasi aktual (`True`) atau proyeksi rencana (`False`). |
| [kind](attributes/kind.md) | ForeignKey opsional (`PROTECT`) ke `CashFlowKind` untuk jenis pergerakan kas khusus di luar arus kas biasa. |
| [number_payment](attributes/number_payment.md) | CharField opsional nomor referensi pembayaran ERP (`account_payment.number_payment`) dengan default string kosong. |
| [objects](attributes/objects.md) | Manager default `CashFlowEntry` berbasis `GuardedQuerySet`. |
| [revenue_centre](attributes/revenue_centre.md) | ForeignKey wajib (`PROTECT`) ke `CenterData` sebagai revenue center sumber dana entri. |
| [revenue_project](attributes/revenue_project.md) | ForeignKey opsional (`PROTECT`) ke `Project` untuk proyek pada sisi penerimaan entri. |
| [status](attributes/status.md) | CharField status transaksi arus kas seperti `Confirmed`, `Processing`, atau `Scheduled`. |
| [updated_at](attributes/updated_at.md) | DateTimeField nullable (`auto_now=True`) yang mencatat waktu perubahan terakhir entri. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa `amount` bernilai lebih besar dari nol dan melempar `ValidationError` jika melanggar. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `CashFlowEntry` dengan check constraint `amount > 0` serta index pada `date`, `updated_at`, `cost_project`, dan `revenue_project`. |
