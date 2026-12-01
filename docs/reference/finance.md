# finance

## `finance.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CaseInsensitiveName` | The lookup of a model whose `name` Treasury types and that name is its identity: any case and any spacing is the |
| `CashFlowEntry` | - |
| `CashFlowEntryOverride` | Keputusan manusia yang menimpa satu kolom hasil ETL, ditempel ulang tiap run. |
| `CashFlowEntrySource` | Asal satu `CashFlowEntry` di sistem luar, untuk ETL yang dijalankan berulang. |
| `CashFlowImportRow` | The import file row a `CashFlowEntry` was made from: the identity `import_cashflow` matches on. |
| `CashFlowKind` | A kind of cash movement that the matrix reports apart from ordinary cash flow. |
| `CenterData` | One center: a KPB, the placeholder center, or a code an Excel file named. |
| `Facility` | A credit line the company holds with a lender in one currency, named as Treasury calls it (`Mandiri KMK`). |
| `FacilityCollateral` | What the lender holds against the whole of `facility`, and until when: a facility with collateral, as opposed to |
| `FacilityLimit` | What Treasury wrote down about `facility` from `date`, in the currency of the facility: the most the company may |
| `FundSource` | A pot of money Treasury names and counts every day (`Kas BNI`, a project's account, `Sisa Bidding`). |
| `OpeningBalance` | The cash a fund source holds in one currency at the start of `date`, as Treasury wrote it down. |
| `Project` | A project, one row per project code: what the ERP says about it and what Treasury decided. |
| `Restoration` | When the used part of a facility's limit becomes available again (`FacilityLimit.restoration`). |

| Function | Ringkasan |
| :--- | :--- |
| `displayed_code` | Kode center dalam bentuk yang dibaca orang: huruf besar. |
| `with_display_columns` | Queryset center yang membawa ketiga kolom ``display_*`` sebagai kolom SQL. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DISPLAY_CODE` | - | - |
| `DISPLAY_DESCRIPTION` | - | - |
| `DISPLAY_NAME` | - | - |
| `LOOKALIKE_SCORE` | - | - |
| `LOOKALIKE_TICK` | - | - |
| `logger` | - | - |

### `class finance.models.CaseInsensitiveName`

```python
class CaseInsensitiveName
```

The lookup of a model whose `name` Treasury types and that name is its identity: any case and any spacing is the
same row. The model declares `name` and a unique constraint on its lower-cased name; this is the part that reads it.
A name is kept with one space between words whoever saves it, the admin included, so what `find` looks for is what
is stored.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `clean_name` | `name` as it is kept: one space between words, none at either end. |
| `find` | The row `name` stands for, or None. Makes nothing. |
| `key` | What makes two names one row, for code that compares names itself. |
| `lookalikes` | `[(name, [names it looks like])]`: each of `names` (each once, as `named` would make it) that is no row yet and |
| `lookalikes_of` | The names a typed `name` looks like, or `[]` when it is a row already or looks like none. |
| `named` | The row `name` stands for, made when none has it; None for a blank name. |
| `save` | - |

##### `clean`

```python
def clean()
```

##### `clean_name`

```python
def clean_name(name)
```

`name` as it is kept: one space between words, none at either end.

##### `find`

```python
def find(name)
```

The row `name` stands for, or None. Makes nothing.

##### `key`

```python
def key(name)
```

What makes two names one row, for code that compares names itself.

##### `lookalikes`

```python
def lookalikes(names)
```

`[(name, [names it looks like])]`: each of `names` (each once, as `named` would make it) that is no row yet and
is alike a row that exists, or alike a name before it in `names`, the closest first. A pair of new names is one
question, asked of the later one.

A new name is a row of its own once saved, so one that is a slip of a name Treasury already counts under makes a
second row that the balances of the first never follow.

##### `lookalikes_of`

```python
def lookalikes_of(name)
```

The names a typed `name` looks like, or `[]` when it is a row already or looks like none.

##### `named`

```python
def named(name)
```

The row `name` stands for, made when none has it; None for a blank name.

`get_or_create` falls back to a read when a second request made the same name first, which the unique
constraint on the lower-cased name turns into an error instead of a second row.

##### `save`

```python
def save(*args, **kwargs)
```

### `class finance.models.CashFlowEntry`

```python
class CashFlowEntry
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ENTRY_TYPE_CHOICES` | - | - |
| `amount` | - | - |
| `amount_display` | - | - |
| `amount_in_idr` | - | - |
| `category` | - | - |
| `converter_on_date` | - | - |
| `cost_centre` | - | - |
| `cost_project` | - | - |
| `currency` | - | - |
| `date` | - | - |
| `description` | - | - |
| `detail` | - | - |
| `entry_type` | - | - |
| `is_actual` | - | - |
| `kind` | - | - |
| `number_payment` | - | - |
| `objects` | - | - |
| `revenue_centre` | - | - |
| `revenue_project` | - | - |
| `status` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class finance.models.CashFlowEntryOverride`

```python
class CashFlowEntryOverride
```

**Bases:** `models.Model`

Keputusan manusia yang menimpa satu kolom hasil ETL, ditempel ulang tiap run.

Sebagian baris hasil ETL mendarat di center pengganti karena kolom sumber di
ERP tidak menjawab pertanyaan yang diajukan kolom tujuannya. Pemegang
prosesnya sering tahu jawabannya per baris, dan sebelum tabel ini tidak ada
tempat menaruhnya: mengetiknya ke entri hilang pada rerun berikutnya karena
`revenue_centre` termasuk kolom yang ditimpa ETL, sedangkan mengubah aturan
pemetaan menggeser seluruh baris sekaligus.

**Kuncinya baris sumber, bukan `CashFlowEntry`.** Entri boleh dihapus dan
dibuat ulang -- `--prune` melakukannya, dan pergantian `split_count` juga --
sedangkan baris ERP yang jadi asalnya tetap. Kunci yang sama persis dengan
`CashFlowEntrySource` supaya keduanya menunjuk hal yang sama tanpa
penerjemahan, termasuk untuk pecahan.

**Bukan "kunci baris ini dari ETL".** Yang ditimpa satu kolom, bukan
barisnya: nominal, tanggal, dan status tetap mengikuti ERP, karena di sana
ERP memang sumber yang benar dan koreksi manusia tidak menjadikannya usang.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `base_revenue_centre_code` | - | - |
| `created_at` | - | - |
| `decided_by` | - | - |
| `reason` | - | - |
| `revenue_centre` | - | - |
| `source_id` | - | - |
| `source_table` | - | - |
| `split_index` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `applies_to` | Apakah koreksi ini masih berlaku untuk hasil ETL sekarang. |

##### `applies_to`

```python
def applies_to(computed_code) -> bool
```

Apakah koreksi ini masih berlaku untuk hasil ETL sekarang.

`computed_code` kode revenue center yang **baru saja** dihitung run ini.
Sama dengan merge base berarti sumbernya belum bergerak sejak koreksi
dibuat, jadi koreksinya masih menjawab keadaan yang sama.

Perbandingannya lewat `center_key`, aturan yang sama dengan yang dipakai
menyimpan kode center di seluruh repo ini -- kode yang sama berejaan
berbeda tidak boleh terbaca sebagai dua center.

### `class finance.models.CashFlowEntrySource`

```python
class CashFlowEntrySource
```

**Bases:** `models.Model`

Asal satu `CashFlowEntry` di sistem luar, untuk ETL yang dijalankan berulang.

Tanpa penanda ini, rerun ETL tidak punya cara membedakan baris yang ia buat
sendiri dari baris yang diisi manusia -- dan keduanya memang hidup
berdampingan, karena sebagian arus kas belum ada di ERP dan tetap diisi lewat
`import_cashflow`. Menghapus-lalu-isi-ulang berdasarkan rentang tanggal akan
ikut menyapu baris manual itu tanpa jejak.

Satu tabel untuk semua tabel sumber, bukan satu tabel per sumber: yang
membedakan asal cukup kolom `source_table`. Itu unit skala yang benar untuk
database sumber yang punya ribuan tabel.

Baris `CashFlowEntry` **tanpa** baris di sini adalah baris milik manusia.
ETL tidak boleh menyentuhnya, dan itulah pertanyaan yang tidak bisa dijawab
oleh `update_or_create` saja.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `entry` | - | - |
| `objects` | - | - |
| `revenue_center_basis` | - | - |
| `source_id` | - | - |
| `source_table` | - | - |
| `split_count` | - | How many entries this source row was split into: its markers under the same table and id. |
| `split_index` | - | - |
| `synced_at` | - | - |

### `class finance.models.CashFlowImportRow`

```python
class CashFlowImportRow
```

**Bases:** `models.Model`

The import file row a `CashFlowEntry` was made from: the identity `import_cashflow` matches on.

A treasury file row has no id, so its identity is its columns (`row_key`, see
`cashflow_duplicates.import_row_key`) and how many identical rows came before it in the same file
(`occurrence`). A file imported again finds every row here and adds nothing; two identical lines in
one file are two transactions and both land. The unique pair makes the database refuse a second
import of the same row, also when two imports run at once.

Separate from `CashFlowEntrySource`: a marker there means the ETL owns the entry and may rewrite or
prune it, which an imported row never is. The key records what was imported, so an entry edited on
its page afterwards is still recognized when the same file comes again.

DEBT: two files that each hold one line identical in every column read as one transaction, and the
second line is skipped; both land only when they sit in one file. A source id column in the import
format would remove it.
DEBT: an entry typed on its page gets no row here, so a file line identical to it lands beside it.
Entries that existed before this table were all given one (migration 0033), typed or imported.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `entry` | - | - |
| `occurrence` | - | - |
| `row_key` | - | - |

### `class finance.models.CashFlowKind`

```python
class CashFlowKind
```

**Bases:** `models.Model`

A kind of cash movement that the matrix reports apart from ordinary cash flow.

An entry with no kind is ordinary. The ETL writes the rows from the voucher
text (`cashflow_transform.KIND_BY_VOUCHER_GROUP`), so a new kind is a code
change there and a data row here, never a schema change.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `name` | - | - |
| `objects` | - | - |

### `class finance.models.CenterData`

```python
class CenterData
```

**Bases:** `models.Model`

One center: a KPB, the placeholder center, or a code an Excel file named.

The ETL writes a KPB (an ERP cost center) or the placeholder here, never a
project: a project is `Project`, named by the project columns of the entry.
A file imported from Excel keeps whatever code its center columns hold.

**Dulu tiga model.** `CostCenter` dan `RevenueCenter` berdiri sendiri-sendiri
di sebelah tabel ini, keduanya menunjuk baris ini lewat FK bernama ``name``,
dan keduanya field-per-field identik: ``code``, ``description``, dan empat
member yang sama persis. Yang membedakan cost dari revenue tidak pernah
sifat center-nya, melainkan **perannya di sebuah `CashFlowEntry`** -- dan
peran itu sudah diwakili dua kolom FK di entri, bukan oleh dua tabel.

Empat hal yang hilang bersama pemisahan itu:

* Satu master bisa punya lebih dari satu baris di sisi yang sama -- tidak ada
  unique constraint yang menahannya -- sehingga entri yang menunjuk kembaran
  tidak terlihat oleh query yang menyaring lewat baris yang satunya.
* Kode center hidup di dua tempat, dan yang di sisi sering kosong sementara
  masternya punya. Setiap pembacaan karena itu harus tahu urutan pinjamnya.
* Setiap lapisan menuliskan ulang "dua sisi, aturan yang sama" sebagai
  kamus berparameter: `CENTER_SIDES` di ETL, `CENTER_KINDS` di view,
  `CENTER_DATA_SIDES` di laman center.
* Form Create/Edit-nya menyunting sisi, bukan center, sehingga kolom ``name``
  yang terbaca sebagai nama sebenarnya menuntut primary key master.

Yang tersisa dari pemisahan itu cuma nama kolom di `CashFlowEntry` --
``cost_centre`` dan ``revenue_centre`` -- dan itu memang harus tinggal:
keduanya menyatakan peran baris itu, bukan tabel yang berbeda.

**Identitasnya ``code``, dan sebelum migrasi 0021 bukan.** ``unique`` dulu
duduk di ``name``, dan itu tidak pernah benar-benar dipilih: model asal
tabel ini lahir dengan ``name`` sebagai satu-satunya kolom teks yang wajib,
lalu kelasnya diganti nama jadi `CenterData` di tempat, dan constraint-nya
ikut. Akibatnya setiap jalur yang harus mencari center lewat kodenya
terpaksa menyimpan **kode** ke kolom ``name``, nama proyek yang sebenarnya
terdorong ke ``description``, dan empat fungsi di modul ini ada semata-mata
untuk membatalkan pertukaran itu saat menggambar.

Kodelah identitas yang benar. Di ERP kode tidak berubah sedangkan
namanya sering diedit, dan `Project` di berkas ini sudah lebih dulu
berbentuk begitu: ``code`` unique, ``name`` keterangan yang boleh apa saja.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `description` | - | - |
| `display_code` | - | Lihat :func:`displayed_code`. |
| `display_description` | - | Keterangan apa adanya. |
| `display_name` | - | Lihat :func:`_named`. |
| `is_main_project` | - | - |
| `name` | - | - |
| `objects` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | Simpan dengan ``code`` dalam bentuk kanonik. |

##### `save`

```python
def save(*args, **kwargs)
```

Simpan dengan ``code`` dalam bentuk kanonik.

`unique` di kolom itu tidak membedakan besar-kecil huruf sendiri, jadi
tanpa penormalan ini satu kode yang diketik huruf besar lewat admin
berdiri sebagai center kedua di sebelah yang dibuat ETL huruf kecil --
persis keadaan yang constraint-nya dipasang untuk mencegah.

**Tidak cukup sendirian**, dan itu memang disengaja: `bulk_create` di
`cashflow_load` tidak memanggil `save`, jadi jalur ETL menormalkan
sendiri lewat `center_key` sebelum barisnya dirakit. Yang dijaga di sini
jalur yang lewat instance -- form, admin, dan shell.

### `class finance.models.Facility`

```python
class Facility
```

**Bases:** `CaseInsensitiveName`, `models.Model`

A credit line the company holds with a lender in one currency, named as Treasury calls it (`Mandiri KMK`).

The name and the currency together are the facility: "BTN" in IDR and "BTN" in USD are two facilities, each with a
limit of its own, and two names that differ only by case are one name (`facility_name_currency_unique_ci`). What the
line allows on a date is a `FacilityLimit` row, in this currency. A lender's limit shared by several currencies is
written as one facility per currency; nothing here adds amounts of different currencies or converts them.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `currency` | - | - |
| `is_idr` | - | - |
| `label` | - | The facility as every list and message names it, since two may share a name: `BTN IDR`. |
| `name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `find` | The facility `name` stands for in `currency` (any case, any spacing), or None. Makes nothing. |
| `label_in_sql` | `label` as a query writes it, for a facility reached through `prefix` (`'payment_method__facility_payment__facility__'`). |
| `named` | The facility `name` stands for in `currency`, made when there is none; None for a blank name. |

##### `find`

```python
def find(name, currency)
```

The facility `name` stands for in `currency` (any case, any spacing), or None. Makes nothing.

##### `label_in_sql`

```python
def label_in_sql(prefix='')
```

`label` as a query writes it, for a facility reached through `prefix` (`'payment_method__facility_payment__facility__'`).

##### `named`

```python
def named(name, currency)
```

The facility `name` stands for in `currency`, made when there is none; None for a blank name.

`get_or_create` falls back to a read when a second request made the same pair first, which the unique constraint
turns into an error instead of a second row.

### `class finance.models.FacilityCollateral`

```python
class FacilityCollateral
```

**Bases:** `models.Model`

What the lender holds against the whole of `facility`, and until when: a facility with collateral, as opposed to
one that is only a limit.

A facility without a row is the plain kind (`FacilityLimit` alone), not one with a gap. The row sits beside the
facility so that the facility, which every document is drawn on, gains no column for one kind of line, and a kind
that turns out wrong is dropped by deleting this table. It is the collateral of the line; the cash blocked for one LC
is `account_payable.InstrumentTerms.collateral`, another fact at another level.

Built on the developer's request of 10 Nov 2026, before any rule reads it: the page shows it and nothing else does.

DEBT: `amount` is a figure in the currency of the facility, read from the columns Treasury asked for (Collateral,
Expiry Date); no one has said whether a facility's collateral is a sum or a description of an asset. Treasury saying
which removes it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `expiry_date` | - | - |
| `facility` | - | - |

### `class finance.models.FacilityLimit`

```python
class FacilityLimit
```

**Bases:** `models.Model`

What Treasury wrote down about `facility` from `date`, in the currency of the facility: the most the company may
draw (`amount`) and the rule for when a used part of it comes back (`restoration`).

A row is never changed. A correction and a new limit are each another row for the same facility, and the limit on a
date is the newest row dated on or before it (`standing_in`): the latest date, and on that date the highest id. The
rows are the log. A limit stands until another row replaces it, as an `OpeningBalance` does. A limit is not cash on
hand, so it is not an `OpeningBalance` and never enters the company's cash total.

What is used of a limit and what remains of it are not written here: they are worked out from the lists the bank sent
and the rule of the row in force (`account_payable.services.facility_usage`).

`restoration` is dated like the limit: a past day is read with the rule written for it. Empty means the rule is not
known, which is allowed and is shown as such.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `Restoration` | - | - |
| `amount` | - | - |
| `date` | - | - |
| `entered_at` | - | - |
| `entered_by` | - | - |
| `facility` | - | - |
| `restoration` | - | - |
| `writer` | - | Who wrote it, as a name; empty once that account is gone. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `by_currency` | What the credit lines hold on `day`, one entry per currency of the facilities with IDR first and then by |
| `standing_in` | `{facility id: row}` of the limits in force on `day`, from `rows` (newest first). |

##### `by_currency`

```python
def by_currency(rows, day)
```

What the credit lines hold on `day`, one entry per currency of the facilities with IDR first and then by
symbol: the currency, the sum of the limits (`limit`) and the rows in force (`lines`) by facility name.

`rows` are the limits newest first, read with their facility and its currency. Each line carries its own date
for the reader to judge the sum by. What is used of them is added elsewhere
(`account_payable.services.facility_usage`), where the bank's lists are.

##### `standing_in`

```python
def standing_in(rows, day)
```

`{facility id: row}` of the limits in force on `day`, from `rows` (newest first).

The first row of each facility that is dated no later than `day`. A facility whose rows all start after `day`
has none yet.

### `class finance.models.FundSource`

```python
class FundSource
```

**Bases:** `CaseInsensitiveName`, `models.Model`

A pot of money Treasury names and counts every day (`Kas BNI`, a project's account, `Sisa Bidding`).

Only the name is stored here. What the pot holds on a day is an `OpeningBalance` row that points at it. The name is
how Treasury types and pastes a source, so two names that differ only by case or spacing are one source
(`fundsource_name_unique_ci`), and renaming one is a change of this row, not of every balance written for it.

It is not ERP's `account.fund.source`, a fund born from a receipt: whether the two lists are the same is not
known, and the link, once it is, is a column here.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |

### `class finance.models.OpeningBalance`

```python
class OpeningBalance
```

**Bases:** `models.Model`

The cash a fund source holds in one currency at the start of `date`, as Treasury wrote it down.

A row is never changed. A correction is another row for the same date, currency and source, and the balance of a
position (a source in a currency; no source is the position of its currency) on a date is its row with the highest
id (`on`). A payment proposal points at the rows it rests on with `PROTECT`; deleting a row takes it off those
proposals first (`cash_balance_delete`), so what is left to stop a delete is a pointer that screen does not know.

A position Treasury has not written for a day is read as the last balance of that position written before it
(`standing_on`), each position on its own: a balance stands until a row of its position with a later `date` ends
it, or past its `expiry_date`, the last day it stands (empty: it goes on). A position whose newest row has expired
has nothing, and the older rows of it do not come back. Nothing is written for that day: the row read keeps its
own `date`, which says whose day it is. The company's cash on a day is the rows standing on it, one per position,
and its IDR total is each amount at the rate of that day (`total_idr`). A source that stops being counted is ended
by an `expiry_date` on its row, written as a correction like any other change, as a currency is.

What the company can still draw on its credit lines is not a balance written here: it is worked out from the
facilities and the bank's lists (`account_payable.services.facility_usage`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `EXPIRY_BEFORE_DAY` | - | - |
| `amount` | - | - |
| `currency` | - | - |
| `date` | - | - |
| `entered_at` | - | - |
| `entered_by` | - | - |
| `expiry_date` | - | - |
| `is_idr` | - | - |
| `label` | - | The amount as a reader writes it: `Rp 1.000.000`, `USD 2.500,50`. |
| `order_key` | - | Where the position sits in a list: rupiah first, then by symbol, then the cash nobody named, then by source. |
| `position` | - | - |
| `source` | - | - |
| `title` | - | What the screens call this position when they name one: `Kas BNI USD`, or `USD` for the cash nobody named. |
| `writer` | - | Who wrote it, as a name; empty once that account is gone. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `audit_text` | `rows` as the audit log keeps them: source, amount, day and id of each, so the row can be found again. |
| `by_day` | `{date: [rows, newest first]}` for the dates from `first` to `last`, both included. |
| `clean` | - |
| `idr_on` | This amount in IDR at the rate of `day`; None when its currency has no rate at all. |
| `on` | The balances written for `day`: the newest row of each position, or an empty list. |
| `position_of` | What a later row replaces: the same source in the same currency. No source is a position of its own. |
| `rate_on` | ``(rate, the date that rate is of)`` that `idr_on` prices this amount with; None for rupiah or without a rate. |
| `standing_by_day` | `{day: balances standing on it}` for each day from `first` to `last`; a day nothing stands on maps to []. |
| `standing_on` | The balances that stand for `day`, IDR first: see `standing_by_day`. |
| `standing_on_written_days` | `[(day, balances standing on it)]` for each day something was written, newest first. |
| `stands_in_on` | Does this row stand in for `day` without being its own, that is, is it carried from the day it was written? |
| `summary` | `rows` as a reader says them in one line, each with the source that holds it: `Rp 5.000.000 Kas BNI, USD 1.000`. |
| `total_idr` | The IDR the `rows` come to at the rates of `day`; None without rows, or when one has no rate. |
| `used_by` | What points at this row with `PROTECT`: the owners, for a row that only joins an owner to it (`OWNER`). |
| `used_by_many` | `{row.pk: what points at that row}`: one read per protecting relation, however many rows. |
| `written_after` | The newest row of each position, of those dated on or before `day` and written after the row `pk`. |

##### `audit_text`

```python
def audit_text(rows)
```

`rows` as the audit log keeps them: source, amount, day and id of each, so the row can be found again.

##### `by_day`

```python
def by_day(first, last)
```

`{date: [rows, newest first]}` for the dates from `first` to `last`, both included.

##### `clean`

```python
def clean()
```

##### `idr_on`

```python
def idr_on(day, rates=None)
```

This amount in IDR at the rate of `day`; None when its currency has no rate at all.

`rates` is a `currency.rates.RateBook` the caller already loaded; a foreign row loads one when it is not given.

##### `on`

```python
def on(day)
```

The balances written for `day`: the newest row of each position, or an empty list.

##### `position_of`

```python
def position_of(source_id, currency_id)
```

What a later row replaces: the same source in the same currency. No source is a position of its own.

##### `rate_on`

```python
def rate_on(day, rates=None)
```

``(rate, the date that rate is of)`` that `idr_on` prices this amount with; None for rupiah or without a rate.

##### `standing_by_day`

```python
def standing_by_day(first, last)
```

`{day: balances standing on it}` for each day from `first` to `last`; a day nothing stands on maps to [].

What stands on a day is the newest row of each position dated on or before it, so the `date` of a row ends the
one before it. A newest row past its `expiry_date` leaves the position empty: the older row is not read again,
since the newer one is what Treasury wrote last. One read serves every day: the newest row of each position
dated on or before `first`, and every row after it up to `last`.

##### `standing_on`

```python
def standing_on(day)
```

The balances that stand for `day`, IDR first: see `standing_by_day`.

##### `standing_on_written_days`

```python
def standing_on_written_days()
```

`[(day, balances standing on it)]` for each day something was written, newest first.

What a proposal would rest on if Treasury chose that day (`PaymentBatch.choose_opening_balance`), so the choice
can show the figures before it is made.

##### `stands_in_on`

```python
def stands_in_on(day)
```

Does this row stand in for `day` without being its own, that is, is it carried from the day it was written?

##### `summary`

```python
def summary(rows)
```

`rows` as a reader says them in one line, each with the source that holds it: `Rp 5.000.000 Kas BNI, USD 1.000`.

##### `total_idr`

```python
def total_idr(rows, day, rates=None)
```

The IDR the `rows` come to at the rates of `day`; None without rows, or when one has no rate.

A partial sum would pass for the whole cash on hand, so a missing rate leaves the total unknown.

##### `used_by`

```python
def used_by()
```

What points at this row with `PROTECT`: the owners, for a row that only joins an owner to it (`OWNER`).

##### `used_by_many`

```python
def used_by_many(rows)
```

`{row.pk: what points at that row}`: one read per protecting relation, however many rows.

A relation whose model names an `OWNER` field (a row that only joins a proposal to its balances) gives what
that field points at, since that is what a reader of the screens knows.

##### `written_after`

```python
def written_after(pk, day)
```

The newest row of each position, of those dated on or before `day` and written after the row `pk`.

### `class finance.models.Project`

```python
class Project
```

**Bases:** `models.Model`

A project, one row per project code: what the ERP says about it and what Treasury decided.

Two kinds of column live here, and they have different owners.

* **ERP facts** (`name`, `state`, `is_active`, `segment`, `schedule_*`) are
  overwritten at every sync by `CashFlowLoader.sync_project_snapshots`. The
  ERP master holds several rows per code (revisions, template copies,
  archived rows); the sync stores the liveliest one. Nothing typed into these
  columns survives the next sync.
* **`is_main_project`** is Treasury's decision, written in the admin and never
  by the ETL. No ERP column can stand in for it: status, business segment
  and schedule end were each tried and none came near the list Treasury means.

`CashFlowEntry.cost_project` and `revenue_project` point here. A row that an
entry points at, or that is marked main, outlives its code in the ERP: the
sync keeps it with the last ERP facts it read, so the entries and the
decision do not lose their project when the ERP drops the code.

**No FK to `CenterData`.** A center is a KPB, and a KPB can serve many
projects, so a project and a center are not paired by a relation. Where a
code is both (the Excel import, the center list's scope), the two are compared
by `cashflow_rules.center_key` on both sides. `code` keeps the spelling the ERP
uses, while `CenterData.code` is canonical lower case.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `is_active` | - | - |
| `is_main_project` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `schedule_end` | - | - |
| `schedule_start` | - | - |
| `segment` | - | - |
| `state` | - | - |
| `synced_at` | - | - |

### `class finance.models.Restoration`

```python
class Restoration
```

**Bases:** `models.TextChoices`

When the used part of a facility's limit becomes available again (`FacilityLimit.restoration`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `NEVER` | - | - |
| `ON_REPAYMENT` | - | - |
| `WHEN_ALL_REPAID` | - | - |

### `finance.models.displayed_code`

```python
def finance.models.displayed_code(code)
```

Kode center dalam bentuk yang dibaca orang: huruf besar.

Kode diketik huruf besar di ERP, tapi yang tersimpan di sini bentuk
kanoniknya: `cashflow_rules.center_key` menurunkan semuanya jadi huruf kecil
supaya satu kode yang datang dari empat jalur impor tidak melahirkan empat
center. Bentuk itu kunci pencocokan -- dan sejak identitas center pindah ke
kolom ``code``, ia juga yang dijaga `unique` -- bukan bentuk yang dibaca.
Huruf besarnya dikembalikan di sini.

Satu tempat untuk semua permukaan, dan itu maksudnya. Sebelumnya tiap
halaman menegakkan sendiri lewat ``text-transform`` di CSS, jadi yang tidak
lewat CSS tetap tampil huruf kecil: kode di baris matriks dan di kepala
grupnya, teks tooltip kepala kolom, label panel combobox, header kolom
Excel, dan header kolom PDF.

Yang dinaikkan cuma kodenya. Nama center diketik bebas dan tidak ikut.

### `finance.models.with_display_columns`

```python
def finance.models.with_display_columns(queryset)
```

Queryset center yang membawa ketiga kolom ``display_*`` sebagai kolom SQL.

Kembaran SQL dari :func:`displayed_code` dan :func:`_named` -- yang
menghitung apa yang benar-benar tercetak di kolom Code, Name, dan
Description. Ada supaya yang **disaring** bisa jadi persis yang
**tergambar**.

Bedanya tinggal satu sekarang, dan itu pun cuma untuk baris yang namanya
kosong: kolom Name menggambar kodenya, jadi filter kolom Name harus
menemukannya lewat kode itu juga. Menyaring ``name`` mentah melewatkan
persis baris yang di layar terbaca cocok.

Dulu jauh lebih dari satu. `_named` lama menaikkan ``description`` jadi nama
untuk setiap center hasil ETL -- di sana ``name`` menyimpan kode proyek,
bukan namanya -- sehingga filter kolom Name selalu nol baris sementara
filter kolom Description menemukan baris yang selnya tergambar kosong.
Migrasi 0021 memindahkan namanya ke kolom Name, dan ketiga aturan tambalan
itu ikut pergi.

Ditulis di sini, berdampingan dengan kedua helper yang ditirunya, bukan di
modul view: dua aturan yang harus sepakat tapi tinggal di dua berkas hanya
sepakat sampai salah satunya disunting. `test_center_list` mengunci
kesepakatan itu baris per baris.

Yang tidak persis sama dan memang tidak perlu: ``TRIM`` SQL membuang spasi,
``str.strip()`` membuang seluruh whitespace. Keduanya cuma berbeda pada teks
yang memuat tab, yang tidak lahir dari satu pun jalur impor yang mengisi
tabel ini.

Menyaringnya tidak bisa memakai index -- tapi ``icontains`` memang tidak
pernah bisa, dengan atau tanpa annotate ini.

## `finance.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CashFlowEntryDeleteView` | - |
| `CashFlowEntryUpdateView` | - |
| `CurrencyCreateView` | - |
| `CurrencyDeleteView` | - |
| `CurrencyUpdateView` | - |
| `FromEntityPage` | An old per-entity page address, sent to the same tab of the one Cash Flow page. |
| `ReturnToTimeline` | Save and Cancel both return to the Timeline tab. |
| `ToCenterList` | Alamat lama yang menyebut satu baris center, dialihkan ke daftarnya. |
| `UsedAsSide` | Chip "Cost center" / "Revenue center": pernah dipakai di sisi itu. |

| Function | Ringkasan |
| :--- | :--- |
| `bahan_banding_download` | Workbook bahan banding yang sudah jadi, sebagai unduhan. |
| `bahan_banding_start` | Nyalakan satu run bahan banding, lalu jawab tanpa menunggunya selesai. |
| `bahan_banding_status` | Keadaan run bahan banding sekarang, sebagai JSON. Ditanyakan berulang. |
| `cash_flow` | One tab of the Cash Flow page. |
| `cash_flow_matrix_card` | Isi kartu matriks, diambil halaman lewat htmx sesudah ia terbuka. |
| `cash_schedule_coverage` | Berapa entri yang tercatat seluruhnya, terlepas dari window yang dibuka. |
| `cash_schedule_data` | JSON slice of the schedule: the entries themselves, plus the balances. |
| `cash_schedule_download_pages` | Daftar potongan berkas untuk menu tombol Download All. |
| `cash_schedule_lifetime` | Net cash flow over all recorded entries, not the page window. |
| `cash_schedule_rows` | Satu halaman baris untuk satu dari keempat tabel cash schedule. |
| `center_card` | Kartu daftar center utuh, diambil halamannya lewat htmx. |
| `center_create` | - |
| `center_delete` | - |
| `center_detail` | Satu center dilihat dari kedua sisinya sekaligus. |
| `center_list` | Daftar center, satu untuk seluruh aplikasi. |
| `center_log_entries` | Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai. |
| `center_log_rows` | Satu tabel log saja, diambil halamannya lewat htmx. |
| `center_log_table_spec` | Deklarasi tabel log entri kas untuk satu sisi. |
| `center_rows` | Tabel daftar center saja, diambil halamannya lewat htmx. |
| `center_search` | Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual. |
| `center_table_spec` | Deklarasi tabel daftar center. |
| `center_update` | - |
| `currency_list` | - |
| `download_cash_schedule_excel` | Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring. |
| `download_center_log_excel` | Entri kas satu center, kedua sisi sekaligus, sebagai Excel. |
| `download_import_template` | Serve template Excel hasil `import_cashflow --export-template`. |
| `download_matrix_excel` | Matrix yang sedang tampil, sebagai .xlsx. |
| `download_matrix_pdf` | - |
| `download_project_log_excel` | The entries of one project, both sides, as Excel: the project page's two tables in one file. |
| `etl_cashflow_history` | Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`. |
| `etl_cashflow_start` | Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai. |
| `etl_cashflow_status` | - |
| `etl_cron_toggle` | Nyalakan atau matikan sinkronisasi terjadwal. |
| `import_cash_flow` | - |
| `matrix_axis_centers` | Center yang pernah dipakai di satu sisi, urut kode -- satu sumbu matriks. |
| `matrix_rows` | Potongan <tr> matriks, diambil halaman lewat htmx. |
| `project_detail` | One project read in three groups: where the money it used came from, what it received, and where its money went. |
| `project_flow_card` | The project flow's card, fetched by the page once it is open. |
| `project_flow_received` | The receipts behind one Received cell, for the popover that opens on it. |
| `project_log_rows` | One log table of a project (or of the entries that name none), fetched by htmx when a page number is clicked. |
| `side_entries_q` | The entries of one side of ``owner`` as a condition: its own column, and the direction and basis the side holds. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CASH_FLOW_DEFAULT_TAB` | - | - |
| `CASH_FLOW_READINGS` | - | - |
| `CENTERED_SCHEDULE_PRESET` | - | - |
| `CENTER_ENTRY_FIELDS` | - | - |
| `CENTER_LOG_PAGE_SIZE` | - | - |
| `CENTER_LOG_SIDES` | - | - |
| `CENTER_PAGE_PARAM` | - | - |
| `CENTER_ROW_PAGE_SIZE` | - | - |
| `CENTER_SEARCH_LIMIT` | - | - |
| `CENTER_SLUG` | - | - |
| `DEFAULT_SCHEDULE_PRESET` | - | - |
| `DEFAULT_SCHEDULE_SPAN` | - | - |
| `ETL_HISTORY_AXES` | - | - |
| `MATRIX_ACTUALITY_CHOICES` | - | - |
| `MATRIX_FILTER_KEYS` | - | - |
| `MATRIX_ROW_PAGE_SIZE` | - | - |
| `MATRIX_SESSION_KEY` | - | - |
| `MATRIX_VIEW_FLOW` | - | - |
| `MATRIX_VIEW_KEY` | - | - |
| `MATRIX_VIEW_PIVOT` | - | - |
| `MATRIX_ZERO` | - | - |
| `MAX_SCHEDULE_POINTS` | - | - |
| `PIVOT_ONLY_KEYS` | - | - |
| `PROJECT_LOG_SIDES` | - | - |
| `RECEIVED_DETAIL_LIMIT` | - | - |
| `SCHEDULE_MEMORY_KEYS` | - | - |
| `SCHEDULE_RANGE_ALL` | - | - |
| `SCHEDULE_ROW_PAGE_SIZE` | - | - |
| `SCHEDULE_SESSION_KEY` | - | - |
| `UNPLACED_PROJECT` | - | - |
| `logger` | - | - |

### `class finance.views.CashFlowEntryDeleteView`

```python
class CashFlowEntryDeleteView
```

**Bases:** `ReturnToTimeline`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_success_url` | - |

##### `get_success_url`

```python
def get_success_url()
```

### `class finance.views.CashFlowEntryUpdateView`

```python
class CashFlowEntryUpdateView
```

**Bases:** `ReturnToTimeline`, `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class finance.views.CurrencyCreateView`

```python
class CurrencyCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class finance.views.CurrencyDeleteView`

```python
class CurrencyDeleteView
```

**Bases:** `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class finance.views.CurrencyUpdateView`

```python
class CurrencyUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class finance.views.FromEntityPage`

```python
class FromEntityPage
```

**Bases:** `RedirectView`

An old per-entity page address, sent to the same tab of the one Cash Flow page.

The entity id is dropped, the query string kept: shared links carry their
date range and center chips.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `permanent` | - | - |
| `query_string` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_redirect_url` | - |

##### `get_redirect_url`

```python
def get_redirect_url(*args, **kwargs)
```

### `class finance.views.ReturnToTimeline`

```python
class ReturnToTimeline
```

Save and Cancel both return to the Timeline tab.

Without `cancel_url` the Cancel button falls back to the page's default tab;
the rule is md_files/design/13-tujuan-sesudah-simpan.md §6.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class finance.views.ToCenterList`

```python
class ToCenterList
```

**Bases:** `RedirectView`

Alamat lama yang menyebut satu baris center, dialihkan ke daftarnya.

Bukan ke baris yang senama: `cost-center/7/edit/` menyebut id baris
`CostCenter`, dan tabel itu sudah tidak ada. Id 7 di tabel center yang
sekarang center yang sama sekali lain, jadi mengalihkannya ke halaman edit
center 7 berarti membuka baris yang keliru tanpa ada yang mengatakannya.

`get_redirect_url` dipanggil tanpa argumen dengan sengaja: `RedirectView`
meneruskan setiap kwarg URL ke `reverse`, dan `finance:center_list` tidak
menerima satu pun.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `pattern_name` | - | - |
| `permanent` | - | - |
| `query_string` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_redirect_url` | - |

##### `get_redirect_url`

```python
def get_redirect_url(*args, **kwargs)
```

### `class finance.views.UsedAsSide`

```python
class UsedAsSide(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

Chip "Cost center" / "Revenue center": pernah dipakai di sisi itu.

Menggantikan pemisahan yang dulu dikerjakan dua halaman. Selama `CostCenter`
dan `RevenueCenter` masih dua tabel, "center mana yang pernah jadi sumber
dana" terjawab oleh keanggotaan tabel; setelah digabung ia jadi pertanyaan
tentang entri, dan pertanyaan tentang entri adalah filter.

`Choice` biasa menyaring ``<lookup>__in``, yang tidak berlaku di sini: yang
disaring bukan nilai sebuah kolom melainkan ada tidaknya baris di tabel
lain. Yang ditimpa cuma :meth:`apply`; bentuk kontrolnya, pembacaan nilainya,
dan ringkasannya tetap milik `Choice`.

Dua chip yang tercentang sekaligus berarti **atau**, bukan dan: yang dicari
orang "pernah dipakai sebagai salah satu dari ini", sejalan dengan setiap
chip lain di panel yang sama.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `finance.views.bahan_banding_download`

```python
def finance.views.bahan_banding_download(request, stamp)
```

Workbook bahan banding yang sudah jadi, sebagai unduhan.

Nama berkasnya diperiksa `BandingStore.resolve`, yang menolak apa pun yang
bentuknya bukan cap waktu **sebelum** menyentuhkannya ke filesystem. Nama
itu datang dari URL, jadi ia dikendalikan siapa pun yang bisa mengetik
alamat.

Haknya sama dengan yang menjalankan, bukan lebih longgar. Isi berkas ini
baris pembayaran ERP apa adanya -- lebih rinci daripada yang tampil di
halaman mana pun -- jadi ia tidak boleh jatuh ke pembaca yang cuma boleh
melihat laporan jadinya.

### `finance.views.bahan_banding_start`

```python
def finance.views.bahan_banding_start(request)
```

Nyalakan satu run bahan banding, lalu jawab tanpa menunggunya selesai.

Haknya diperiksa lagi di sini walau tombolnya memang cuma dirender untuk
admin: POST-nya bisa dikirim tanpa lewat halaman ini. Begitu juga rentang
tanggalnya, yang di layar sudah dibatasi `type="date"` — pembatas itu ada di
browser, bukan di server.

### `finance.views.bahan_banding_status`

```python
def finance.views.bahan_banding_status(request)
```

Keadaan run bahan banding sekarang, sebagai JSON. Ditanyakan berulang.

### `finance.views.cash_flow`

```python
def finance.views.cash_flow(request, tab=CASH_FLOW_DEFAULT_TAB)
```

One tab of the Cash Flow page.

The tab not being viewed is not rendered at all: only one tab's content is
ever on the page.

### `finance.views.cash_flow_matrix_card`

```python
def finance.views.cash_flow_matrix_card(request)
```

Isi kartu matriks, diambil halaman lewat htmx sesudah ia terbuka.

Panel filter, kepala kolom, kaki tabel, dan angka pembanding di bawahnya --
semua yang menuntut agregat entri kas. Barisnya sendiri masih menyusul lagi
sesudah ini lewat :func:`matrix_rows`; yang dikirim dari sini cuma lipatan
baris beserta kepalanya.

Pemisahannya dari halaman bukan demi menghemat pekerjaan -- pekerjaan yang
sama tetap dikerjakan, cuma di permintaan berikutnya -- melainkan demi punya
tempat untuk mengatakan "sedang dimuat". Selama selusin agregat itu
dikerjakan sebelum `render`, tidak ada satu byte pun yang sudah sampai ke
browser, jadi tidak ada halaman yang bisa menampung penandanya.

**Dipanggil dua kali dalam satu kunjungan**: sekali saat halamannya terbuka,
dan sekali lagi tiap kali pemilih cakupan di kepalanya dipindahkan -- kontrol
itu menukar kartu ini, bukan memuat ulang halamannya. Cakupan yang sudah
pernah dimuat dipasang lagi dari salinan di browser, jadi berpindah
bolak-balik tidak sampai ke sini lagi.

### `finance.views.cash_schedule_coverage`

```python
def finance.views.cash_schedule_coverage(request)
```

Berapa entri yang tercatat seluruhnya, terlepas dari window yang dibuka.

Halaman cuma menggambar entri di dalam rentang tanggalnya, dan itu memang
benar -- tapi window yang terisi *sebagian* terbaca persis sama dengan data
yang isinya memang cuma segitu. Kedua ujungnya sudah punya suara: tidak ada
entri sama sekali diganti panel ajakan import, dan tabel yang kosong di
dalam window menyebut window-nya lalu menunjuk kontrol rentang. Yang di
tengah -- 27 baris tergambar dari 470 yang tercatat -- tidak punya suara
sampai angka ini ada.

Dipisah dari render halamannya dengan alasan yang sama seperti
`cash_schedule_download_pages`: COUNT(*) di sini tidak ikut dibatasi window
seperti query lain di halaman ini, jadi ia diambil sesudah halamannya
terlihat alih-alih jadi ongkos yang dibayar setiap kunjungan.

Dipecah actual/planned karena keduanya duduk di tab yang berbeda; satu
angka gabungan tidak menjawab tab yang sedang dilihat.

### `finance.views.cash_schedule_data`

```python
def finance.views.cash_schedule_data(request)
```

JSON slice of the schedule: the entries themselves, plus the balances.

Totals, the daily series and the tables are all derived from ``entries`` on
the client, which lets it merge a fetched slice into what it already has.

Dipakai dua keadaan yang kelihatannya berbeda tapi menempuh jalan yang sama:
window yang digeser orangnya, dan window **pertama** saat halamannya baru
dibuka. Yang kedua dulu ditanam di dalam HTML; memindahkannya ke sini
membuat halaman itu terkirim tanpa menunggu satu entri pun dibaca, dan
sekaligus menghapus bentuk payload kedua yang harus dijaga tetap sejalan
dengan yang ini.

### `finance.views.cash_schedule_download_pages`

```python
def finance.views.cash_schedule_download_pages(request)
```

Daftar potongan berkas untuk menu tombol Download All.

Dihitung di sini dan bukan ikut dirender bersama halamannya: ``COUNT(*)``
atas seluruh tabel tidak dibatasi window seperti query lain di cash
schedule, dan halaman yang dibuka cuma untuk melihat chart tidak perlu
membayarnya. Yang membayar hanya yang benar-benar membuka menunya.

``pages`` kosong berarti seluruhnya muat dalam satu berkas — menunya
menawarkan satu tautan polos, bukan daftar berisi satu baris.

### `finance.views.cash_schedule_lifetime`

```python
def finance.views.cash_schedule_lifetime(request)
```

Net cash flow over all recorded entries, not the page window.

Fetched after the page opens (like the coverage notice): it adds up every
actual entry, which the first paint should not pay.

### `finance.views.cash_schedule_rows`

```python
def finance.views.cash_schedule_rows(request)
```

Satu halaman baris untuk satu dari keempat tabel cash schedule.

Halaman ini menggambar sepuluh baris sekaligus. Sebelumnya kesepuluhnya
dipilih di browser dari seluruh entri window yang sudah diunduh, jadi yang
dibayar tiap kunjungan besar data dan bukan besar yang tergambar -- dan pada
rentang "seluruh entri tercatat" itu berarti belasan MB JSON untuk sepuluh
baris yang terlihat.

Karena barisnya dipotong di server, penyaringnya ikut pindah ke sini: kotak
cari, Category, dan Status yang cuma menyaring halaman yang sedang termuat
adalah filter yang berbohong. Yang membacanya modul yang sama dengan tombol
Download Filtered (``cash_schedule_filters``), jadi berkas unduhan dan tabel
di layar mustahil menyaring dengan aturan berbeda.

``table`` menyebut kuadrannya (``pi``/``po``/``ai``/``ao``) dan diuji
terhadap daftar yang sah, bukan dipakai apa adanya: ia menentukan entri mana
yang dibaca.

Daftar isi kedua dropdown ikut dikirim hanya di halaman pertama. Ia tidak
berubah selama window-nya sama, dan menghitungnya ulang tiap tombol
halaman ditekan berarti dua query tambahan untuk jawaban yang itu-itu juga.

### `finance.views.center_card`

```python
def finance.views.center_card(request)
```

Kartu daftar center utuh, diambil halamannya lewat htmx.

Dipanggil saat pemilih cakupan di kepala tabel dipindahkan. Yang dikirim
balik kartunya, bukan region tabel seperti :func:`center_rows`: berpindah
cakupan mengganti angka ringkasan, hidden input `main` di panel filter, dan
kontrol cakupannya sendiri -- ketiganya di luar region tabel, dan yang
tertinggal di antaranya akan bercerita tentang cakupan yang sudah tidak di
layar.

Markupnya sama persis dengan yang dirender halaman, karena keduanya merender
berkas yang sama (``finance/_center_card.html``).

### `finance.views.center_create`

```python
def finance.views.center_create(request)
```

### `finance.views.center_delete`

```python
def finance.views.center_delete(request, pk)
```

### `finance.views.center_detail`

```python
def finance.views.center_detail(request, pk)
```

Satu center dilihat dari kedua sisinya sekaligus.

Menggantikan halaman detail revenue center, yang cuma bisa menjawab separuh
pertanyaannya: ia menyaring `revenue_centre` saja, jadi "dipakai di mana saja
aku" terjawab sementara "pakai dana dari mana saja aku" tidak punya tempat
sama sekali. Keduanya sifat satu center yang sama, jadi yang benar satu
halaman dengan dua tabel, bukan dua halaman dengan satu tabel masing-masing.

Kedua tabel dibangun di sini seluruhnya, tidak menyusul lewat htmx seperti
matriks: yang dihitung di muka cuma dua `COUNT(*)` per tabel plus enam
agregat kartu, bukan perkalian baris x kolom yang jumlahnya mengikuti data.

### `finance.views.center_list`

```python
def finance.views.center_list(request)
```

Daftar center, satu untuk seluruh aplikasi.

Menggantikan `cost_center_list` dan tabel center yang dulu berdiri di bawah
matriksnya. Dua halaman daftar berhenti masuk akal begitu
keduanya menyunting baris yang sama: tombol Create di masing-masing membuat
hal yang persis sama, dan Edit di satu halaman mengubah apa yang tergambar
di halaman satunya tanpa ada yang mengatakannya.

### `finance.views.center_log_entries`

```python
def finance.views.center_log_entries(side, center_data, sides=CENTER_LOG_SIDES)
```

Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai.

``sides`` makes it read a `Project` just as well (`PROJECT_LOG_SIDES`); the lookup is the same.

Satu lookup langsung ke kolom center-nya. Sebelum kedua sisi digabung, ini
harus menyeberang FK ``<sisi>__name`` supaya **seluruh** baris center milik
master itu ikut terjaring -- tidak ada unique constraint yang menahan satu
master punya baris kembar di sisi yang sama, dan halaman yang menyaring
lewat satu id diam-diam menyembunyikan entri yang menunjuk kembarannya.
Keadaan itu tidak punya cara untuk lahir lagi.

``select_related`` menutup persis apa yang dicetak tiap baris: simbol mata
uang, dan center lawannya.

``id`` ikut jadi kunci urut. Tanggal saja tidak menentukan urutan secara
unik, dan paginasi atas urutan yang tidak pasti bisa menampilkan entri yang
sama di dua halaman sekaligus melewatkan yang lain.

``amount_idr_sql`` is what the search box compares ``amount`` against: the
column holds amounts in several currencies, and only rupiah can be put on
one side of ``>``.

### `finance.views.center_log_rows`

```python
def finance.views.center_log_rows(request, pk, side)
```

Satu tabel log saja, diambil halamannya lewat htmx.

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabel itu -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh,
jadi satu klik di kaki tabel yang satu tidak ikut menghitung ulang enam
agregat kartu di atasnya maupun memindahkan tabel yang satunya.

Angka ringkasan di kartu tidak ikut terkirim dan karena itu tidak ikut
tertukar di browser (03 §6).

### `finance.views.center_log_table_spec`

```python
def finance.views.center_log_table_spec(side, sides=CENTER_LOG_SIDES)
```

Deklarasi tabel log entri kas untuk satu sisi.

Kepala kolom, panel filter, dan kaki bernomor halamannya dibaca dari daftar
ini, jadi ketiganya tidak bisa berbeda pendapat tentang kolom mana yang ada
dan bagaimana ia disaring (06 §2).

Tiga tebakan yang dibiarkan apa adanya karena memang sudah benar: ``date``
jadi dua kotak tanggal, ``entry_type`` jadi chip Inflow/Outflow dari
`choices` model, dan kolom center lawannya jadi chip berisi **center yang
benar-benar muncul di entri center ini** -- persis daftar yang jadi jawaban
tabel ini, dan `Choice.resolve` menurunkannya jadi kotak search sendiri
kalau ternyata lebih dari `CHOICE_MAX`.

Dua yang disebut sendiri:

* ``amount`` has no range boxes (``filter=None``): the column holds several
  currencies, and a bound on it would compare a thousand rupiah with a
  thousand dollars. It is in the search box instead, as ``amount``, and
  there it is compared in rupiah (``amount_idr_sql`` of
  :func:`center_log_entries`); an entry whose currency has no rate never
  passes a comparison.
* Actual/planned tidak punya kolom sendiri -- ia dicetak menempel pada
  Status, seperti di tabel yang digantikan halaman ini -- jadi ia berdiri
  sebagai filter tambahan. Bentuknya chip, bukan kotak centang yang ditebak
  `autodetect` dari `BooleanField`: kotak centang cuma bisa mengatakan
  "actual saja", sementara yang ditanyakan orang juga "planned saja".
  Nilainya ``True``/``False`` karena itu yang dibaca `BooleanField.to_python`
  kembali jadi boolean.

### `finance.views.center_rows`

```python
def finance.views.center_rows(request)
```

Tabel daftar center saja, diambil halamannya lewat htmx.

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabelnya -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh.

Panel filter dan angka ringkasan di kepala tabel tidak ikut terkirim dan
karena itu tidak ikut tertukar di browser.

### `finance.views.center_search`

```python
def finance.views.center_search(request)
```

Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual.

Bentuk balikannya kontrak ``data-combobox-src`` di
``static/js/shared/combobox.js``: ``results`` berisi ``{id, label}``, dan
``truncated`` memberi tahu panelnya bahwa masih ada yang tidak muat sehingga
ia bisa meminta kata kuncinya dipersempit.

**Satu endpoint untuk kedua field center di form entri manual.** Dulu dua,
satu per sisi, karena keduanya menawarkan baris dari tabel yang berbeda;
sekarang keduanya memilih dari daftar center yang sama, dan yang membedakan
perannya di entri yang sedang diisi -- bukan daftar yang ditawarkan.

Yang dicari persis kedua bagian label yang ditawarkan panelnya -- ``str()``
center merangkai `display_code` dan `display_name`, dan kolom hasil
`with_display_columns` adalah kembaran SQL keduanya. Menyaring field
mentahnya membuat panel ini tidak menemukan label yang ia tulis sendiri:
nama proyek center hasil ETL tinggal di ``description``, sementara ``name``
cuma memuat kodenya.

``icontains``, bukan ``startswith``: yang dicari orang biasanya potongan kode
di tengah, dan justru ketidakmampuan itulah yang membuat type-ahead bawaan
``<select>`` tidak menolong pada tabel center sebesar ini.

Tidak disaring ke center yang punya entri kas seperti halaman daftar center.
Mencatat entri untuk center yang belum pernah dipakai justru cara center itu
mulai terpakai, jadi menyembunyikannya di sini menutup satu-satunya jalan
keluar dari keadaan itu.

### `finance.views.center_table_spec`

```python
def finance.views.center_table_spec()
```

Deklarasi tabel daftar center.

Satu deklarasi dipakai tiga tempat sekaligus -- kepala kolom, panel filter,
dan kaki bernomor halaman -- jadi ketiganya tidak bisa berbeda pendapat
tentang kolom mana yang ada dan bagaimana ia disaring.

**Satu deklarasi, bukan satu per sisi.** Sebelum kedua model center
digabung, fungsi ini menerima ``kind`` dan membangun dua tabel yang berbeda
hanya pada model dan rute CRUD-nya -- salah satu dari tiga tempat di
codebase ini yang menuliskan ulang "dua sisi, aturan yang sama".

Ketiga kolom teksnya menyaring kolom hasil `with_display_columns`, yaitu
kembaran SQL dari property ``display_*`` yang benar-benar dicetak di layar.
Menyaring field mentahnya melewatkan baris yang di layar terbaca persis
cocok dengan yang diketik: ``display_name`` menaikkan ``description`` jadi
nama untuk setiap center hasil ETL, yang membuat filter atas ``name``
mencari nama proyek di kolom yang cuma memuat kodenya.

`Search`-nya disebut sendiri, tidak ditebak: jalan yang disaring adalah
annotate, bukan field model, jadi tidak ada field di ujungnya yang bisa
dibaca `autodetect` untuk menebak bentuk kontrolnya. Ini pintu override yang
memang disediakan `Column.filter`.

Tiga filter tidak lahir dari sebuah kolom, dan cuma satu di antaranya yang
berdiri di luar panel. Yang dua -- "In use" dan "Used as" -- bertanya ke
tabel entri kas, yang tidak punya kolom di tabel ini, dan keduanya tetap di
dalam panel: pemilih cakupan di luar panel disediakan untuk pilihan yang
**membagi habis** isi tabelnya (06 §6), sedangkan "pernah dipakai sebagai
cost" dan "sebagai revenue" justru saling beririsan -- satu proyek biasanya
keduanya.

Yang satu lagi, cakupan proyek utama, memenuhi keempat syarat itu dan
karena itu :class:`~ship_monitor.tables.Scope`. Ia menyaring kolom di baris
center itu sendiri, bukan bertanya ke tabel lain.

### `finance.views.center_update`

```python
def finance.views.center_update(request, pk)
```

### `finance.views.currency_list`

```python
def finance.views.currency_list(request)
```

### `finance.views.download_cash_schedule_excel`

```python
def finance.views.download_cash_schedule_excel(request)
```

Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring.

Dua tombol memakai view yang sama dan cuma querystringnya yang membedakan.
"Download Excel" di header halaman mengirim URL polos dan mendapat seluruh
entri; "Download Filtered" di panel chart mengirim rentang tanggal beserta
keempat set filter tabel, sehingga berkasnya sama isinya dengan yang terbaca
di layar saat tombolnya diklik.

``?page=N&size=S`` memotongnya jadi berkas ke-N dari ``S`` baris (`_export_size`).
URL tanpa ``page`` tetap mengirim seluruhnya; yang memakai potongan itu menu di
tombol Download All, yang tahu ada berapa halaman karena halamannya sudah
menghitung. Berkasnya ditulis sambil dibuat, dan satu mesin hanya menyusun
beberapa berkas sekaligus (`excel_budget.slot`): yang kehabisan tempat dijawab 503.

### `finance.views.download_center_log_excel`

```python
def finance.views.download_center_log_excel(request, pk)
```

Entri kas satu center, kedua sisi sekaligus, sebagai Excel.

"Download Excel" mengirim URL polos dan mendapat seluruh entri center ini
dari kedua sisi. "Download Filtered" mengirim querystring kedua panel
filter tabel log (`used_*` dan `funded_*`), dan berkasnya jadi union dari
baris yang lolos filter tiap sisi -- sisi yang tidak disaring tetap
menyumbang seluruh barisnya, karena `BoundTable.filtered` jatuh balik ke
queryset dasarnya saat tidak ada filter aktif di sisi itu. Ini otomatis
benar untuk "cuma satu sisi difilter" tanpa cabang khusus.

Jalur tanpa filter memakai satu query OR alih-alih membentuk dan
menyatukan dua `BoundTable`: hasilnya sama (union dua queryset dasar yang
saling lepas sisi cost/revenue-nya persis populasi OR ini), tapi jalur ini
yang paling sering dipakai -- setiap kunjungan "Download Excel" polos --
jadi ia tidak perlu membayar dua query dan dedupe Python untuk kasus biasa.

### `finance.views.download_import_template`

```python
def finance.views.download_import_template(request)
```

Serve template Excel hasil `import_cashflow --export-template`.

### `finance.views.download_matrix_excel`

```python
def finance.views.download_matrix_excel(request)
```

Matrix yang sedang tampil, sebagai .xlsx.

Perakit workbooknya dipakai bersama perintah ``export_matrix_excel`` dan
membaca konteks yang sama dengan halaman, jadi berkas yang terunduh tidak
bisa berbeda dari tabel tempat tombolnya diklik -- termasuk filternya, yang
ikut lewat query string persis seperti pada tautan PDF.

Berbeda dari PDF yang membulatkan ke milyar demi muat di selembar A4, di
sini angkanya utuh dalam rupiah dan tersimpan sebagai number, jadi masih
bisa dijumlah dan dipivot ulang di Excel.

### `finance.views.download_matrix_pdf`

```python
def finance.views.download_matrix_pdf(request)
```

### `finance.views.download_project_log_excel`

```python
def finance.views.download_project_log_excel(request, pk=None)
```

The entries of one project, both sides, as Excel: the project page's two tables in one file.

Everything else is `download_center_log_excel`'s, including what "Filtered" means; the period the
page was opened with narrows both the plain and the filtered file, as it narrows the tables.

### `finance.views.etl_cashflow_history`

```python
def finance.views.etl_cashflow_history(request)
```

Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`.

Sumbernya `SnapshotStore`, bukan `RunStore`: yang terakhir cuma mengenal
run yang dipicu tombol di halaman ini, sedangkan snapshot ditulis dari
dalam command itu sendiri terlepas dari siapa yang memicunya -- jadi run
cron tiap pagi ikut tercatat di sini tanpa halaman perlu tahu wrapper
cron itu ada. Itu juga yang menjawab pertanyaan "sync-nya menghasilkan
apa" yang tidak dijawab status run/cron saja: status cuma bilang
selesai/gagal, bukan apakah ada baris yang benar-benar bergerak.

Admin only, alasan yang sama dengan panel Sync: yang ditarik toh berakhir
di halaman yang sama, tapi ini tetap rincian operasional yang bukan untuk
semua orang.

### `finance.views.etl_cashflow_start`

```python
def finance.views.etl_cashflow_start(request)
```

Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai.

Haknya diperiksa lagi di sini walau tombolnya memang cuma dirender untuk
admin: POST-nya bisa dikirim tanpa lewat halaman ini. Begitu juga keadaan
ClickHouse -- yang dipakai layar bisa saja potret beberapa menit lalu.

### `finance.views.etl_cashflow_status`

```python
def finance.views.etl_cashflow_status(request)
```

### `finance.views.etl_cron_toggle`

```python
def finance.views.etl_cron_toggle(request)
```

Nyalakan atau matikan sinkronisasi terjadwal.

Yang berpindah satu berkas penanda di folder run, dan itu saja. Crontab
mesinnya tidak pernah dibaca maupun ditulis dari sini -- alasan lengkapnya
di `ship_monitor/cron_switch`. Yang membaca penanda itu wrapper yang
dijalankan cron tiap pagi, jadi saklarnya berlaku pada run terjadwal
berikutnya, bukan pada yang sedang berjalan.

Haknya sama dengan tombol Sync: yang mematikan sinkronisasi harian
memutuskan untuk semua orang yang membaca angkanya besok pagi. Diperiksa
lagi di sini walau tombolnya memang cuma dirender untuk admin, karena
POST-nya bisa dikirim tanpa lewat halaman ini.

### `finance.views.import_cash_flow`

```python
def finance.views.import_cash_flow(request)
```

### `finance.views.matrix_axis_centers`

```python
def finance.views.matrix_axis_centers(side, include_ids=())
```

Center yang pernah dipakai di satu sisi, urut kode -- satu sumbu matriks.

Sebelum `CostCenter` dan `RevenueCenter` dilipat ke `CenterData`, ini
seluruh isi tabel sisinya -- dan tabel itu **bukan** salinan seluruh center:
`CashFlowLoader._resolve_centers` cuma membuat baris di sisi yang
benar-benar dilihatnya, jadi 'Pengembalian PMN2021' punya baris cost tanpa
punya baris revenue. Keanggotaan tabel itulah yang menjawab "pernah jadi
sumber dana atau tidak".

Satu tabel berarti pertanyaan itu tidak lagi bisa dijawab keanggotaan, dan
yang menggantikannya `Exists` ke kolom entri sisi itu -- satu index lookup
per center yang berhenti di baris pertama. Beda satu-satunya dari perilaku
lama: center yang barisnya pernah dibuat tapi entrinya sudah pindah tidak
lagi menempati sumbu sebagai kolom yang seluruh selnya kosong.

``include_ids`` ikut tampil walau gagal tes itu, dan itu aturan yang sama
dengan chip di panel filter (02 §3): pilihan yang sedang terpasang tidak
pernah hilang dari layar. Filter terakhir dipulihkan dari session dan URL
lama masih beredar, jadi center yang entrinya sudah pindah tetap harus punya
barisnya -- kalau tidak, pilihannya menyaring tanpa satu pun penanda.

Dua pemanggil di luar halaman -- `export_matrix_excel` dan
`compare_matrix_pivot` -- membaca sumbu yang sama persis dengan halamannya:
berkas unduhan yang barisnya berbeda dari tabel tempat tombolnya diklik
bukan export, melainkan laporan kedua.

### `finance.views.matrix_rows`

```python
def finance.views.matrix_rows(request)
```

Potongan <tr> matriks, diambil halaman lewat htmx.

Yang dikirim balik cuma baris. Footer, kepala kolom, dan subtotal grup tidak
ikut dihitung ulang di sini dan tidak ikut tertukar di browser, jadi angka
ringkasan di halaman tidak pernah bergerak mengikuti berapa banyak baris
yang sudah dimuat.

Filternya dibaca ulang dari query string yang sama dengan halamannya, dan
kolomnya dibaca dari `cols` -- daftar yang dikirim halaman itu sendiri, jadi
selnya tidak bisa berbeda jumlah dari kepala tabel yang menampungnya.
Karena kolomnya sudah diketahui, agregatnya cukup dipersempit ke cost center
yang benar-benar dirender: biayanya mengikuti besar potongan, bukan besar
tabel kas.

`cols` yang tidak ada -- URL yang diketik tangan, atau halaman yang masih
terbuka dari versi sebelumnya -- tetap dilayani, dengan harga agregat penuh:
kolom kosong baru bisa dibuang setelah semuanya dijumlah.

### `finance.views.project_detail`

```python
def finance.views.project_detail(request, pk=None)
```

One project read in three groups: where the money it used came from, what it received, and where its money went.

The figures are the project's column and row of the project flow (`project_flow_summary`),
for the period the flow was opened with; each group's table lists the entries behind its figure
and they add up to it (`PROJECT_LOG_SIDES`). The figures of "Funded by" and "Used", and the rows
of their breakdowns, narrow their table to the entries they add up (`OtherProject`).

Without a ``pk`` it is the page of the entries that name no project, which the project flow shows as
its Unknown project: the same three groups, read for ``revenue_project`` and ``cost_project`` being empty.

### `finance.views.project_flow_card`

```python
def finance.views.project_flow_card(request)
```

The project flow's card, fetched by the page once it is open.

Lazy for the reason the pivot's is: the aggregate reads the whole ledger, and
a page that computes it before `render` has nowhere to say it is working.
Called again each time the scope control is pressed, which swaps this card.

### `finance.views.project_flow_received`

```python
def finance.views.project_flow_received(request)
```

The receipts behind one Received cell, for the popover that opens on it.

``project`` is a project id, or ``unknown`` for the receipts that name no project: the head
without one. The period is the card's (`_ProjectFlowSelection`), and only actual entries
count. Answers ``{"text", "lines"}``: the three largest receipts in rupiah, then one line
for the rest, so everything listed adds up to the cell.

Fetched when the popover opens and not rendered with the card, because the card would carry
one list per project and most are never opened.

### `finance.views.project_log_rows`

```python
def finance.views.project_log_rows(request, side, pk=None)
```

One log table of a project (or of the entries that name none), fetched by htmx when a page number is clicked.

### `finance.views.side_entries_q`

```python
def finance.views.side_entries_q(config, owner)
```

The entries of one side of ``owner`` as a condition: its own column, and the direction and basis the side holds.
