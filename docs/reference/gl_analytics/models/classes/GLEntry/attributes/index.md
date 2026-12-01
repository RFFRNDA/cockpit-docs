# Attributes (GLEntry)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [account](account.md) | - | CharField nama akun buku besar pada baris entri GL. |
| [account_code](account_code.md) | - | CharField kode akun buku besar (`Account/Code`) pada baris entri GL. |
| [amount_in_currency](amount_in_currency.md) | - | DecimalField nominal transaksi dalam mata uang asli dokumen (default `0.0`). |
| [analytic_account](analytic_account.md) | - | CharField opsional nama akun analitik dari ekspor GL. |
| [cost_center](cost_center.md) | - | CharField opsional nama cost center pada baris entri GL. |
| [cost_center_code](cost_center_code.md) | - | CharField opsional kode cost center yang diekstrak saat unggah ekspor GL. |
| [credit](credit.md) | - | DecimalField nominal sisi kredit dalam IDR (default `0.0`). |
| [currency](currency.md) | - | CharField kode mata uang baris entri GL (default `'IDR'`). |
| [currency_rate](currency_rate.md) | - | DecimalField nilai kurs pada baris entri GL (default `1.0`). |
| [date](date.md) | - | DateField tanggal pembukuan baris entri GL. |
| [debit](debit.md) | - | DecimalField nominal sisi debit dalam IDR (default `0.0`). |
| [fa_object_asset_name](fa_object_asset_name.md) | - | TextField opsional nama aset tetap (`FA Object/Asset Name`) pada baris GL. |
| [fa_object_code](fa_object_code.md) | - | CharField opsional kode objek aset tetap (`FA Object/Code`) pada baris GL. |
| [fund_code](fund_code.md) | - | CharField opsional kode sumber dana (`Fund Code`) pada baris GL. |
| [id_number](id_number.md) | - | CharField opsional nomor identitas pada baris ekspor GL. |
| [journal](journal.md) | - | CharField nama jurnal pembukuan baris entri GL. |
| [journal_entry](journal_entry.md) | - | CharField nomor entri jurnal (`Journal Entry`) pada baris GL. |
| [label](label.md) | - | TextField opsional uraian atau teks voucher baris entri GL. |
| [number_payment](number_payment.md) | - | CharField opsional nomor referensi pembayaran pada baris GL. |
| [objects](objects.md) | - | Manager default `GLEntry` berbasis `GLEntryQuerySet`. |
| [partner](partner.md) | - | CharField opsional nama mitra atau vendor pada baris entri GL. |
| [project](project.md) | - | CharField nama proyek pada baris entri GL. |
| [project_code](project_code.md) | - | CharField kode proyek yang diekstrak dari kolom `Project/Code` saat impor. |
| [quantity](quantity.md) | - | DecimalField kuantitas pada baris entri GL (default `0.0`). |
| [reference](reference.md) | - | TextField opsional teks referensi dokumen pada baris GL. |
| [status](status.md) | - | CharField status pembukuan entri GL (default `'Posted'`). |
| [voucher_text](voucher_text.md) | - | TextField opsional teks voucher transaksi pada baris GL. |
| [voucher_type](voucher_type.md) | - | CharField jenis voucher jurnal (`Journal Entry/Journal/Voucher Type`). |
| [wbs](wbs.md) | - | CharField opsional kode atau nama WBS pada baris entri GL. |
