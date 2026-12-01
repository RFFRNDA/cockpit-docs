# inbox

## `inbox.api`

Pintu masuk untuk app yang ingin memberi kabar ke seseorang.

Hanya fungsi Python; sengaja tidak ada endpoint HTTP untuk mengirim, jadi tidak
ada orang atau mesin di luar proses ini yang bisa menulis ke kotak masuk
orang lain.

`inbox` tidak mengimpor app pengirim. Daftar siapa yang menerima apa tetap milik
app pengirim (lihat `shipfund/notifications.py`); yang dikerjakan di sini hanya
mencatat dan membacakan, dan meneruskan kabar yang tercatat ke WhatsApp orangnya
bila ia punya nomor dan tidak mematikan jenis kabarnya (`kirim`).

Tiap pengiriman menyebut jenis kabarnya (`inbox.kinds`), yang dideklarasikan
pengirimnya. Kata-kata tiap kabar juga dideklarasikan pengirimnya
(`inbox.notices.Notice`), supaya admin bisa menggantinya, dan kabar yang diulang dikenali dari
notifikasinya, bukan dari judulnya.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `jumlah_belum_dibaca` | Jumlah pemberitahuan milik `user` yang belum dibaca, paling banyak `BADGE_BATAS + 1`. |
| `jumlah_untuk_halaman` | `jumlah_belum_dibaca` untuk user request ini, sekali per request. |
| `kirim` | Catat satu pemberitahuan `notice` untuk `penerima`, sebuah user, dan kirim juga ke WhatsApp-nya bila ia mau. |
| `kirim_banyak` | `kirim` untuk sekumpulan user sekaligus, dengan satu serah-terima ke WhatsApp untuk semuanya. |
| `kirim_banyak_sekali` | `kirim_sekali` for many users, with one hand-over to WhatsApp for all: None is skipped, and a user named twice is told once. |
| `kirim_sejak` | `kirim`, except None when `penerima` was already sent this `notice` for `url` at or after `sejak`, read or not. |
| `kirim_sekali` | `kirim`, tapi tidak mengulang selama `penerima` masih punya kabar `notice` belum dibaca untuk `url` yang sama. |
| `sidik_kotak` | Satu string yang berubah kapan pun isi kotak masuk `user` berubah. |
| `terbaru` | `batas` pemberitahuan terbaru milik `user`, hanya kolom yang dicetak panel. |
| `texted` | The people a text of `kind` can go to: active, with a WhatsApp number, and not switched off. |
| `tujuan_aman` | True kalau `url` kosong atau path di situs ini. |
| `whatsapp_key` | The key the gateway sends once per number by: the notice itself, so a repeated hand-over sends once. |
| `whatsapp_text` | The text of the notice `row` for a phone: title, message, and the page link. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BADGE_BATAS` | - | - |

### `inbox.api.jumlah_belum_dibaca`

```python
def inbox.api.jumlah_belum_dibaca(user)
```

Jumlah pemberitahuan milik `user` yang belum dibaca, paling banyak `BADGE_BATAS + 1`.

Dihitung di atas irisan, bukan seluruh baris: badge tidak pernah menulis
lebih dari "99+", jadi mencacah ribuan baris untuk angka yang akan dipotong
adalah kerja yang dibuang. 0 untuk yang belum login.

### `inbox.api.jumlah_untuk_halaman`

```python
def inbox.api.jumlah_untuk_halaman(request)
```

`jumlah_belum_dibaca` untuk user request ini, sekali per request.

Satu halaman boleh memasang lebih dari satu lonceng (header dan panel
samping); hitungannya tidak diulang.

### `inbox.api.kirim`

```python
def inbox.api.kirim(penerima, notice, url='', **values)
```

Catat satu pemberitahuan `notice` untuk `penerima`, sebuah user, dan kirim juga ke WhatsApp-nya bila ia mau.

Mengembalikan baris `Notification` yang dibuat. `url` yang bukan path di situs ini ditolak dengan ValueError:
pengirimnya bug di kode pemanggil, bukan kondisi data, jadi diam-diam membuangnya akan menyembunyikan bug itu.

### `inbox.api.kirim_banyak`

```python
def inbox.api.kirim_banyak(penerima, notice, url='', **values)
```

`kirim` untuk sekumpulan user sekaligus, dengan satu serah-terima ke WhatsApp untuk semuanya.

Yang None dilewati dan yang kembar dibuang: daftar penerima biasanya disusun
dari kolom tugas yang boleh kosong dan dari peran yang boleh dipegang orang
yang sama, dan satu orang tidak menerima kabar yang sama dua kali.

### `inbox.api.kirim_banyak_sekali`

```python
def inbox.api.kirim_banyak_sekali(penerima, notice, url='', **values)
```

`kirim_sekali` for many users, with one hand-over to WhatsApp for all: None is skipped, and a user named twice is told once.

Returns the rows made.

### `inbox.api.kirim_sejak`

```python
def inbox.api.kirim_sejak(penerima, notice, url='', *, sejak, **values)
```

`kirim`, except None when `penerima` was already sent this `notice` for `url` at or after `sejak`, read or not.

For a notice about a moment (a deadline passing): it is made once per moment, and not again because the person
opened it and the thing it asks for is still undone.

### `inbox.api.kirim_sekali`

```python
def inbox.api.kirim_sekali(penerima, notice, url='', **values)
```

`kirim`, tapi tidak mengulang selama `penerima` masih punya kabar `notice` belum dibaca untuk `url` yang sama.

Untuk kejadian yang bisa terpicu berkali-kali sebelum orangnya sempat membuka
kotak masuk (satu sinkronisasi mengubah belasan baris yang sama-sama
menggugurkan jawabannya): salinan kedua tidak menambah informasi di atas yang
pertama, juga tidak di WhatsApp. Mengembalikan baris yang dibuat, atau None bila tidak membuat.

### `inbox.api.sidik_kotak`

```python
def inbox.api.sidik_kotak(user)
```

Satu string yang berubah kapan pun isi kotak masuk `user` berubah.

Dipakai sebagai ETag panel: panel yang dibuka lagi tanpa kabar baru dijawab
304 tanpa merender atau mengirim daftarnya. Satu query agregat yang memakai
indeks `penerima`: baris baru menggeser `pk` terbesar, baris yang dibaca
menggeser `dibaca_pada` terbesar dan hitungan belum-dibaca, baris yang
dihapus menggeser total.

### `inbox.api.terbaru`

```python
def inbox.api.terbaru(user, batas)
```

`batas` pemberitahuan terbaru milik `user`, hanya kolom yang dicetak panel.

### `inbox.api.texted`

```python
def inbox.api.texted(kind)
```

The people a text of `kind` can go to: active, with a WhatsApp number, and not switched off.

### `inbox.api.tujuan_aman`

```python
def inbox.api.tujuan_aman(url)
```

True kalau `url` kosong atau path di situs ini.

Pemberitahuan diikuti dengan redirect ke `url`, jadi nilai yang menunjuk host
lain (`//host`, `https://host`, `javascript:`) membuat kotak masuk jadi
pintu pengalihan ke situs luar. Hanya path yang diawali satu `/` yang lolos.

### `inbox.api.whatsapp_key`

```python
def inbox.api.whatsapp_key(row)
```

The key the gateway sends once per number by: the notice itself, so a repeated hand-over sends once.

### `inbox.api.whatsapp_text`

```python
def inbox.api.whatsapp_text(row)
```

The text of the notice `row` for a phone: title, message, and the page link.

The link needs `COCKPIT_PUBLIC_URL`; without it the text goes without the link, which still tells the person
that something waits for them.

## `inbox.models`

Kotak masuk bersama: satu pemberitahuan untuk satu orang.

App ini tidak tahu siapa pengirimnya. App lain memanggil `inbox.api.kirim` dengan
judul, pesan, dan tujuan yang sudah jadi; `inbox` tidak mengimpor satu pun app
pengirim, jadi panahnya satu arah dan app ini bisa dipakai pengirim berikutnya
tanpa disentuh.

In-app, and WhatsApp for whoever has a number and has not switched the kind off
(`inbox.api.kirim`, `WhatsAppOptOut`); no email. The
reason is an answer already given to the pentest report (*host header
injection* rests on this application sending no email);
`ship_monitor.tests.test_pentest_claims` guards it. The WhatsApp link is built
from `COCKPIT_PUBLIC_URL`, never from a request's host. Adding email is a
review of that answer with the repo owner, not work in this app.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `NoticeText` | What an admin wrote for one notice (`inbox.notices.Notice`), in place of the words the code has. |
| `Notification` | Satu pemberitahuan untuk satu penerima. |
| `WhatsAppOptOut` | One kind of notice (`inbox.kinds`) one person does not want texted to their WhatsApp. |

### `class inbox.models.NoticeText`

```python
class NoticeText
```

**Bases:** `models.Model`

What an admin wrote for one notice (`inbox.notices.Notice`), in place of the words the code has.

A blank field says what the code says. The row of a notice is made when the admin list is opened, so every notice
declared is there to edit; a row whose key no sender declares any more is ignored. `key` is the key the sender
declared. What may be typed is checked by the admin form (`inbox.admin`), and `inbox.notices.in_force` leaves unused
whatever it could not fill in.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `body` | - | - |
| `key` | - | - |
| `title` | - | - |

### `class inbox.models.Notification`

```python
class Notification
```

**Bases:** `models.Model`

Satu pemberitahuan untuk satu penerima.

"Sudah dibaca" adalah `dibaca_pada` yang terisi, bukan bool terpisah: satu
kolom menjawab "sudah?" dan "kapan?" sekaligus, dan tidak ada keadaan
setengah (bool True tanpa waktu). Jumlah yang belum dibaca dihitung dari
kolom itu, tidak disimpan.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `dibaca_pada` | - | - |
| `dibuat_pada` | - | - |
| `judul` | - | - |
| `penerima` | - | - |
| `pesan` | - | - |
| `repeat_key` | - | - |
| `sudah_dibaca` | - | - |
| `url` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `tandai_dibaca` | Isi `dibaca_pada` kalau belum; yang sudah dibaca tidak digeser waktunya. |

##### `tandai_dibaca`

```python
def tandai_dibaca()
```

Isi `dibaca_pada` kalau belum; yang sudah dibaca tidak digeser waktunya.

### `class inbox.models.WhatsAppOptOut`

```python
class WhatsAppOptOut
```

**Bases:** `models.Model`

One kind of notice (`inbox.kinds`) one person does not want texted to their WhatsApp.

A kind is on until a row says otherwise, so the table holds only what people switched off. `kind` is the key a
sender declared; a row whose kind no sender declares any more is ignored, and nothing is lost by leaving it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `kind` | - | - |
| `user` | - | - |

## `inbox.views`

Halaman kotak masuk dan potongan untuk lonceng. Tiap orang hanya menyentuh barisnya sendiri.

Rutenya dipasang tanpa `app_name`, jadi `AppAccessMiddleware` tidak
mencocokkannya ke modul sebuah role: kotak masuk milik semua yang login, bukan
satu modul yang dibuka lewat peran. Yang menjaganya `masuk` (potongan dan
aksi) dan `masuk_halaman` (halaman kotak masuk sendiri) di sini, dan
penyaringan `penerima=request.user` di setiap query.

Permintaan dari lonceng (`X-Requested-With: XMLHttpRequest`) dan dari tabel
(`HX-Request`) tidak pernah dijawab halaman login: sesi yang berakhir dijawab 401
tanpa badan, karena redirect yang diikuti `fetch` atau htmx sampai ke pemanggilnya
sebagai 200 berisi halaman login (md_files/design/07-pemuatan-lazy.md §7.1).

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `baris` | Region tabelnya saja, diambil lewat htmx saat nomor halaman diklik. |
| `buka` | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya (skrip: kembalikan jumlahnya). |
| `daftar` | - |
| `jumlah` | Hanya jumlah belum dibaca, untuk lonceng yang menyegarkan badge-nya. |
| `panel` | N pemberitahuan terbaru sebagai potongan HTML, diminta lonceng saat panelnya dibuka. |
| `preferences` | The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp. |
| `tabel_spec` | Deklarasi tabel kotak masuk milik `user`. |
| `tandai_semua` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BARIS_PER_HALAMAN` | - | - |
| `PANEL_BAWAAN` | - | - |
| `PANEL_MAKS` | - | - |
| `masuk` | - | - |
| `masuk_halaman` | - | - |

### `inbox.views.baris`

```python
def inbox.views.baris(request)
```

Region tabelnya saja, diambil lewat htmx saat nomor halaman diklik.

### `inbox.views.buka`

```python
def inbox.views.buka(request, pk)
```

Tandai satu pemberitahuan terbaca, lalu ikuti tautannya (skrip: kembalikan jumlahnya).

### `inbox.views.daftar`

```python
def inbox.views.daftar(request)
```

### `inbox.views.jumlah`

```python
def inbox.views.jumlah(request)
```

Hanya jumlah belum dibaca, untuk lonceng yang menyegarkan badge-nya.

### `inbox.views.panel`

```python
def inbox.views.panel(request)
```

N pemberitahuan terbaru sebagai potongan HTML, diminta lonceng saat panelnya dibuka.

`private, no-cache`: browser boleh menyimpannya tetapi menanyakan ke server
tiap kali, dan pertanyaan itu dijawab 304 selama kotak masuknya tidak
berubah.

### `inbox.views.preferences`

```python
def inbox.views.preferences(request)
```

The person's own notification settings: for each declared kind, whether it is texted to their WhatsApp.

Anyone signed in has it and touches only their own rows. Every kind is listed to everyone: who receives a kind
is decided by the sender's own rules, and a person who is texted must always find the box to stop it. The number
itself is not edited here: it is how the Secretary knows who is writing, and a number anyone may type could be
somebody else's.

A save sent with `fetch` is answered in place (`answer_in_place`); a plain POST is redirected back here.

### `inbox.views.tabel_spec`

```python
def inbox.views.tabel_spec(user)
```

Deklarasi tabel kotak masuk milik `user`.

Kolom `dibuat_pada` jadi dua kotak tanggal, `judul` dan `pesan` masuk ke kotak
query tabel, semuanya tebakan `autodetect` dari field-nya (06 §3). Kolom
status memakai filter tulisan sendiri: "belum dibaca" adalah `dibaca_pada`
kosong, dan tebakan untuk field tanggal-waktu akan memberinya rentang tanggal.

### `inbox.views.tandai_semua`

```python
def inbox.views.tandai_semua(request)
```
