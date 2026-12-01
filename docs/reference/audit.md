# audit

## `audit.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `LogEntryInduk` | Satu induk dari satu baris audit log: objek yang "memuat" objek yang berubah. |

### `class audit.models.LogEntryInduk`

```python
class LogEntryInduk
```

**Bases:** `models.Model`

Satu induk dari satu baris audit log: objek yang "memuat" objek yang berubah.

Baris log milik `auditlog` dan tidak bisa ditambahi kolom tanpa mengubah
tabel pihak ketiga, jadi hubungannya ke induk tinggal di tabel sendiri: satu
baris per (baris log, induk). Induknya transitif -- log sebuah cucu punya
baris untuk anaknya dan untuk kakeknya sekaligus -- sehingga membaca riwayat
satu objek tetap satu filter. Aturan siapa yang jadi induk dan cara
mengisinya di :mod:`audit.induk`.

Induk ditunjuk dengan ``(content_type, object_pk)``, bukan FK, karena
induknya bisa sudah dihapus sementara baris log-nya harus tetap terhubung
ke sana -- persis alasan `auditlog` sendiri menyimpan ``object_pk`` sebagai
teks.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `content_type` | - | - |
| `log_entry` | - | - |
| `object_pk` | - | - |

## `audit.views`

Halaman audit log: satu tabel, dua pemanggil.

Halamannya dan endpoint paginasinya merakit konteks dari fungsi yang sama
(:func:`_log_context`) dan merender partial tabel yang sama, jadi tabel yang
dikirim saat halaman dibuka dan tabel yang mendarat saat nomor halaman diklik
tidak bisa berbeda bentuk -- alasan lengkapnya di md_files/design/06 §2.

Siapa yang boleh membukanya tidak diputuskan di sini. `AppAccessMiddleware`
mencocokkan `app_name` rute ini ke modul sebuah role, dan karena ``audit``
tidak disebut di role mana pun, yang lolos cuma `superadmin` -- satu-satunya
role yang punya ``'*'``. Itu bawaan yang benar untuk log ini: isinya perbuatan
orang lain.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `LogRow` | Satu baris log yang sudah siap dicetak. |

| Function | Ringkasan |
| :--- | :--- |
| `log` | Halaman audit log. |
| `log_entries` | Every row of the log, newest first. |
| `log_rows` | Region tabelnya saja, diambil halamannya lewat htmx saat nomor halaman diklik. |
| `log_table_spec` | Deklarasi tabel audit log. |
| `may_read_log` | Whether `user` may read what other people did: whoever may open the audit module, which no role names, so |
| `newest_first` | `entries`, newest first, with what a page prints of each read in the same query: without `select_related` a |
| `prepare_row` | Satu `LogEntry` jadi satu :class:`LogRow`. |
| `recent_rows` | The newest `limit` rows as `LogRow`s, of everyone or of `actor` alone. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACTION_SLUG` | - | - |
| `NOTE_LABELS` | - | - |
| `RECENT_LIMIT` | - | - |

### `class audit.views.LogRow`

```python
class LogRow
```

**Bases:** `NamedTuple`

Satu baris log yang sudah siap dicetak.

Template tidak bisa membandingkan `action` sebuah baris dengan
``LogEntry.Action.ACCESS`` -- bahasa templatenya sengaja tidak punya
konstanta -- jadi bedanya diputuskan di sini dan yang menyeberang cuma
hasilnya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `access_query` | `str` | - |
| `action_slug` | `str` | - |
| `changes` | `list` | - |
| `entry` | `LogEntry` | - |
| `is_system` | `bool` | - |
| `notes` | `list` | - |
| `who` | `str` | - |

### `audit.views.log`

```python
def audit.views.log(request)
```

Halaman audit log.

### `audit.views.log_entries`

```python
def audit.views.log_entries()
```

Every row of the log, newest first.

### `audit.views.log_rows`

```python
def audit.views.log_rows(request)
```

Region tabelnya saja, diambil halamannya lewat htmx saat nomor halaman diklik.

Yang dikirim balik cuma kepala kolom, baris, dan kaki bernomornya. Panel
filter dan angka ringkasan di kepala tabel tidak ikut, jadi keduanya tidak
ikut tertukar di browser.

### `audit.views.log_table_spec`

```python
def audit.views.log_table_spec()
```

Deklarasi tabel audit log.

Kolom `changes` menolak filternya sendiri dengan ``filter=None``. Ia
`JSONField` yang isinya berbeda bentuk untuk tiap model -- tidak ada kotak
search maupun chip yang bisa menyaringnya dengan cara yang berarti, dan
yang ditebak `autodetect` untuk field yang tidak dikenalnya adalah kotak
`icontains` atas teks JSON mentahnya. Kotak itu akan mencari ``"role":
["dept_head"`` dan bukan "role", jadi ia menjanjikan pencarian yang tidak
dipegangnya.

Lima kolom sisanya tidak menyebut filter apa pun dan tidak perlu:
`timestamp` jadi dua kotak tanggal, `actor` dan `content_type` jadi chip
berisi nilai yang benar-benar dipakai barisnya, `action` jadi chip dari
`choices`-nya, dan `object_repr` jadi kotak search. Semuanya tebakan
`autodetect` dari field di ujung lookup-nya -- 06 §3.

### `audit.views.may_read_log`

```python
def audit.views.may_read_log(user)
```

Whether `user` may read what other people did: whoever may open the audit module, which no role names, so
the one who holds `*` and whoever has been given it by grant.

### `audit.views.newest_first`

```python
def audit.views.newest_first(entries)
```

`entries`, newest first, with what a page prints of each read in the same query: without `select_related` a
page of 25 rows pays 51 queries.

### `audit.views.prepare_row`

```python
def audit.views.prepare_row(entry)
```

Satu `LogEntry` jadi satu :class:`LogRow`.

Bukan `_prepare` -- dipakai juga dari `audit.admin` untuk halaman History
per objek di panel admin, jadi namanya publik.

### `audit.views.recent_rows`

```python
def audit.views.recent_rows(limit=RECENT_LIMIT, actor=None)
```

The newest `limit` rows as `LogRow`s, of everyone or of `actor` alone.
