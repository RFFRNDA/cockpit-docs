# GLEntry

One line of the ledger export. The export carries no line id, so an upload replaces the whole table.

## Definition

- **Type:** Class
- **Namespace:** `gl_analytics.models`
- **Bases:** `models.Model`

```python
class GLEntry
```

## Remarks

The export's combined columns are not kept beside their parts: `Project/Code` and `Cost Center/Code` give
their code to `project_code` and `cost_center_code` at upload, and `balance` is debit less credit, read
from the two (dropped as stored columns in migration 0005).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [account](attributes/account.md) | CharField nama akun buku besar pada baris entri GL. |
| [account_code](attributes/account_code.md) | CharField kode akun buku besar (`Account/Code`) pada baris entri GL. |
| [amount_in_currency](attributes/amount_in_currency.md) | DecimalField nominal transaksi dalam mata uang asli dokumen (default `0.0`). |
| [analytic_account](attributes/analytic_account.md) | CharField opsional nama akun analitik dari ekspor GL. |
| [cost_center](attributes/cost_center.md) | CharField opsional nama cost center pada baris entri GL. |
| [cost_center_code](attributes/cost_center_code.md) | CharField opsional kode cost center yang diekstrak saat unggah ekspor GL. |
| [credit](attributes/credit.md) | DecimalField nominal sisi kredit dalam IDR (default `0.0`). |
| [currency](attributes/currency.md) | CharField kode mata uang baris entri GL (default `'IDR'`). |
| [currency_rate](attributes/currency_rate.md) | DecimalField nilai kurs pada baris entri GL (default `1.0`). |
| [date](attributes/date.md) | DateField tanggal pembukuan baris entri GL. |
| [debit](attributes/debit.md) | DecimalField nominal sisi debit dalam IDR (default `0.0`). |
| [fa_object_asset_name](attributes/fa_object_asset_name.md) | TextField opsional nama aset tetap (`FA Object/Asset Name`) pada baris GL. |
| [fa_object_code](attributes/fa_object_code.md) | CharField opsional kode objek aset tetap (`FA Object/Code`) pada baris GL. |
| [fund_code](attributes/fund_code.md) | CharField opsional kode sumber dana (`Fund Code`) pada baris GL. |
| [id_number](attributes/id_number.md) | CharField opsional nomor identitas pada baris ekspor GL. |
| [journal](attributes/journal.md) | CharField nama jurnal pembukuan baris entri GL. |
| [journal_entry](attributes/journal_entry.md) | CharField nomor entri jurnal (`Journal Entry`) pada baris GL. |
| [label](attributes/label.md) | TextField opsional uraian atau teks voucher baris entri GL. |
| [number_payment](attributes/number_payment.md) | CharField opsional nomor referensi pembayaran pada baris GL. |
| [objects](attributes/objects.md) | Manager default `GLEntry` berbasis `GLEntryQuerySet`. |
| [partner](attributes/partner.md) | CharField opsional nama mitra atau vendor pada baris entri GL. |
| [project](attributes/project.md) | CharField nama proyek pada baris entri GL. |
| [project_code](attributes/project_code.md) | CharField kode proyek yang diekstrak dari kolom `Project/Code` saat impor. |
| [quantity](attributes/quantity.md) | DecimalField kuantitas pada baris entri GL (default `0.0`). |
| [reference](attributes/reference.md) | TextField opsional teks referensi dokumen pada baris GL. |
| [status](attributes/status.md) | CharField status pembukuan entri GL (default `'Posted'`). |
| [voucher_text](attributes/voucher_text.md) | TextField opsional teks voucher transaksi pada baris GL. |
| [voucher_type](attributes/voucher_type.md) | CharField jenis voucher jurnal (`Journal Entry/Journal/Voucher Type`). |
| [wbs](attributes/wbs.md) | CharField opsional kode atau nama WBS pada baris entri GL. |

## Methods

| Method | Description |
| :--- | :--- |
| [balance](methods/balance.md) | Debit less credit, what ERP's `account_move_line.balance` is, for one row read without `with_balance`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi nama tampilan `GL Entry` / `GL Entries` serta urutan default `-date` dan `id`. |
