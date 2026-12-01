# shipfund

## `shipfund.models`

ShipFund: PT PAL sebagai penerbit, investor sebagai pemodal.

Dua pihak dalam akadnya: PT PAL dan investor, tanpa vendor dan tanpa
penyelenggara pihak ketiga -- itu yang membedakannya dari PICM
(`investment_marketplace` dkk.) yang alurnya lima pihak dan berhenti di
pembayaran ke vendor.

Pihak ketiga yang tetap ada satu, dan ia bukan pihak dalam akadnya: **bank
kustodian yang memegang uangnya.** Ia tidak menempatkan dana, tidak menanggung
rugi, dan tidak pernah membuka aplikasi ini -- yang dikerjakannya menerima
instruksi dan mengabarkan hasilnya. Karena itu ia tidak punya akun yang bekerja
di sini dan tidak muncul di pemilih persona; batasnya di `escrow.py`.

**Yang ditulis untuk bisa dicabut ke repo sendiri sisi investornya** -- katalog,
halaman campaign, penempatan dana, portofolio, dan batas ke kustodian yang
melayani keempatnya. Sisi internal (Issuer Desk, surveyor, orang produksi, meja
review admin) tidak harus ikut pindah, dan tidak ada rencana yang menuntutnya.

Aturan di bawah tetap berlaku untuk seluruh app walau maksudnya cuma separuh,
dan itu bukan kelebihan kehati-hatian: kedua sisi memakai model yang sama. Satu
`ForeignKey` keluar app dari mana pun -- termasuk dari model yang cuma dipakai
Issuer Desk -- menyeret seluruh grafik relasinya ikut serta, dan sisi investor
tidak bisa lagi berdiri sendiri. Karena itu:

- Tidak ada `ForeignKey` keluar app, satu pun. Proyek dirujuk lewat
  `Campaign.kode_proyek` ditambah snapshot namanya, bukan FK ke
  `pinishi.Project`. Yang membuat PICM tidak bisa dicabut persis itu:
  `InvestmentProject` FK ke `pinishi.Project` sekaligus OneToOne ke
  `scm.PurchaseOrderIssue`, dan `escrow.MilestonePayment` FK ke
  `pinishi.TaskRegister`.
- User dirujuk lewat `settings.AUTH_USER_MODEL`, tidak pernah mengimpor
  `custom_auth.models.CustomUser` langsung.
- Seluruh perhitungan tinggal di `calculations.py` yang tidak mengimpor Django.

Angkanya karangan: modul ini showcase, tidak memegang uang.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Bank` | Bank yang bisa dipilih investor, sebagai baris dan bukan `choices`. |
| `Campaign` | Satu proyek PT PAL yang dananya digalang. |
| `Disbursement` | Pencairan dana dari rekening escrow ke PT PAL, satu per milestone. |
| `Document` | Satu berkas bukti, digantung ke hal yang dibuktikannya. |
| `FixedReturnScheme` | Imbal hasil tetap. Untung-rugi proyek jadi urusan PT PAL. |
| `HoldingAccount` | Rekening escrow satu campaign, di bank kustodian. |
| `Investor` | Profil pemodal. Satu user, satu profil. |
| `Milestone` | Satu tahap fisik pembangunan kapal. |
| `MinimumReturnScheme` | Bagi hasil yang imbal hasilnya tidak turun di bawah satu lantai. |
| `Mutation` | Satu baris di ledger rekening escrow. |
| `Notification` | Satu pemberitahuan untuk satu orang. |
| `Order` | Satu penempatan dana oleh satu investor di satu campaign. |
| `PaymentSchedule` | Satu baris pembayaran: kapan, berapa, pokok atau imbal hasil. |
| `ProfitSharingScheme` | Mudharabah. Yang disepakati nisbahnya, bukan nominalnya. |
| `Scheme` | Cara imbal hasil sebuah campaign dihitung. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `PERSEN` | - | - |

### `class shipfund.models.Bank`

```python
class Bank
```

**Bases:** `models.Model`

Bank yang bisa dipilih investor, sebagai baris dan bukan `choices`.

Daftarnya berubah tanpa ada yang menyentuh repo ini: bank merger, berganti
nama, atau berhenti melayani transfer ritel. Daftar yang tertulis di kode
menuntut deploy untuk tiap perubahan seperti itu, sementara daftar yang
tertulis di tabel cukup satu baris di panel admin.

Isinya diterbitkan `seed_bank`, terpisah dari `seed_shipfund`. Keduanya
sama-sama data contoh, tapi yang di sini tidak ikut dibuang bersama campaign
dan investor contoh: tanpa satu pun baris di kelas ini, dropdown di halaman
penempatan dana dan di kotak Payout Account berdiri kosong.

**Barisnya tidak dihapus, dinonaktifkan.** `Order.bank_setor` menunjuk ke
sini dan ia catatan sejarah -- dari bank mana uang sebuah penempatan datang
tidak berubah karena banknya hari ini sudah tidak melayani siapa pun. Itu
yang dijaga `PROTECT` pada kedua FK ke kelas ini, dan itu juga guna
:attr:`aktif`: yang tidak aktif hilang dari dropdown tanpa hilang dari baris
yang terlanjur menunjuknya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `aktif` | - | - |
| `nama` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `pilihan` | Bank yang boleh dipilih: yang aktif, plus yang sedang terpilih. |

##### `pilihan`

```python
def pilihan(terpilih_id=None)
```

Bank yang boleh dipilih: yang aktif, plus yang sedang terpilih.

Bagian kedua bukan kelonggaran melainkan syarat supaya dropdown-nya
tidak berbohong. Bank yang dinonaktifkan sesudah seorang investor
memilihnya tetap jadi isi kolomnya, dan daftar yang tidak memuatnya
membuat halaman memajang pilihan kosong untuk baris yang sebenarnya
terisi -- lalu menyimpannya kembali dalam keadaan itu.

### `class shipfund.models.Campaign`

```python
class Campaign
```

**Bases:** `models.Model`

Satu proyek PT PAL yang dananya digalang.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BELUM_DITAWARKAN` | - | - |
| `DIGERAKKAN_UANG` | - | - |
| `STATUS_BERJALUR_SENDIRI` | - | - |
| `STATUS_CHOICES` | - | - |
| `TANPA_PEKERJAAN_FISIK` | - | - |
| `ada_pencairan_cair` | - | Ada tahap yang dananya benar-benar sudah keluar dari escrow? |
| `bersifat_indikasi` | - | - |
| `bobot_tahap` | - | Jumlah bobot seluruh tahap, dalam persen. |
| `boleh_diajukan` | - | Masih bisa dikirim ke meja admin? |
| `boleh_dibatalkan` | - | Masih bisa dibatalkan berikut pengembalian dana investornya? |
| `boleh_melaporkan_progres` | - | Progres fisik tahapnya sudah berarti untuk dilaporkan? |
| `boleh_menerima_penempatan` | - | Campaign ini boleh menerima penempatan dana hari ini? |
| `boleh_mengeluarkan_dana` | - | Instruksi keluar dari rekening escrow campaign ini masih sah? |
| `bulan_per_periode` | - | - |
| `catatan_review` | - | - |
| `catatan_skema` | - | Peringatan yang wajib menempel pada skema tertentu, atau string kosong. |
| `dana_terkumpul` | - | - |
| `deskripsi` | - | - |
| `dibuat_pada` | - | - |
| `ditinjau_oleh` | - | - |
| `ditinjau_pada` | - | - |
| `diubah_pada` | - | - |
| `judul` | - | - |
| `kode_proyek` | - | - |
| `laba_rencana` | - | - |
| `minimum_ticket` | - | - |
| `nama_proyek` | - | - |
| `nilai_proyek` | - | - |
| `owner` | - | - |
| `pendanaan_belum_dibuka` | - | Tanggal bukanya belum sampai? |
| `pendanaan_sudah_ditutup` | - | Tanggal tutupnya sudah lewat? |
| `perhitungan` | - | Skema campaign ini dalam bentuk yang dimengerti `calculations`. |
| `persen_terkumpul` | - | - |
| `progres_dilaporkan` | - | Progres menurut laporan orang produksi, terverifikasi atau belum. |
| `progres_terverifikasi` | - | Progres yang sudah dilewatkan surveyor. |
| `rencana_belum_utuh` | - | Kalimat yang menyebut apa yang menahan rencana ini dikirim ke review. |
| `setara_indikasi` | - | Indikasi imbal hasil setara persen per tahun pada laba rencana. |
| `shipyard` | - | - |
| `sisa_dana` | - | - |
| `skema` | - | - |
| `status` | - | - |
| `surveyor` | - | - |
| `syarat` | - | Syarat campaign ini dalam bentuk yang dimengerti `calculations`. |
| `tahap_bentrok_urutan` | - | pk tahap yang mulainya mendahului tahap bernomor lebih kecil. |
| `tanggal_buka` | - | - |
| `tanggal_tutup` | - | - |
| `target_dana` | - | - |
| `tenor_bulan` | - | - |
| `tidak_punya_kewajiban_lagi` | - | Tiap penempatan yang pernah jadi uang sudah lunas? |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `is_visible_to` | Whether the viewer may read this campaign: its page and its files. |
| `recount_raised` | Lock this row, recount `dana_terkumpul` from the ledger, and save it. |
| `status_menurut_ledger` | Status campaign ini menurut uang yang benar-benar sudah bergerak. |

##### `clean`

```python
def clean()
```

##### `is_visible_to`

```python
def is_visible_to(internal)
```

Whether the viewer may read this campaign: its page and its files.

`internal` is whether the viewer works on the PT PAL side of the module
(`kemampuan.sisi_internal`), as opposed to only investing in it. The
page passes the answer for the account its persona selects and the
media route the answer for the account itself, so the status test
lives here once.

##### `recount_raised`

```python
def recount_raised()
```

Lock this row, recount `dana_terkumpul` from the ledger, and save it.

The definition: executed SETORAN minus executed PENGEMBALIAN on this
campaign's escrow account. Issuer funding (PENDANAAN) is not investor
money and does not count; neither do instructions the custodian has not
executed. The result is stored as it is, negative included, because a
negative total means the ledger refunded more than it took and hiding
it would hide that.

The one writer of the column: every money path and the seed call this,
and the row lock makes two custodian messages for one campaign recount
one after the other instead of both from the same old ledger.

##### `status_menurut_ledger`

```python
def status_menurut_ledger()
```

Status campaign ini menurut uang yang benar-benar sudah bergerak.

Satu tangga, dan arahnya cuma maju: terkumpul penuh, dana mulai cair,
lalu kewajiban ke investor habis. Ditulis sebagai satu fungsi dan bukan
sebagai `if` yang tersebar di `escrow.py` karena dua pemanggilnya harus
sependapat -- kabar kustodian yang membukukan setiap kejadian uang, dan
seed yang menyusun keadaan contoh sekaligus di akhir. Aturan yang
disalin ke pemanggil kedua adalah cara paling mudah demo memajang
campaign yang statusnya tidak mungkin terjadi di aplikasinya.

Yang **tidak** dikerjakan di sini: menyimpan. Fungsi ini menjawab, dan
yang memutuskan menyimpannya `escrow._majukan_campaign` -- supaya
pertanyaannya bisa ditanyakan template dan tes tanpa menulis apa pun.

### `class shipfund.models.Disbursement`

```python
class Disbursement
```

**Bases:** `models.Model`

Pencairan dana dari rekening escrow ke PT PAL, satu per milestone.

Bertahap, bukan sekaligus: itu kendali pertama yang dipegang investor. Kalau
dana cair penuh di hari pertama, tidak ada apa pun yang tersisa untuk
dilaporkan ke investor selain janji.

Kendali keduanya di status di bawah. `DIINSTRUKSIKAN` bukan hiasan proses:
ia menandai bahwa PT PAL **meminta** dana cair, dan bahwa yang memutuskan
dana benar-benar berpindah adalah kustodian, bukan orang yang menekan
tombolnya. Sebelum status ini ada, `DisburseView` menandai `CAIR` sekaligus
mengurangi saldo dalam satu transaksi yang sama -- yang artinya penerbitnya
memindahkan uang investor atas keputusannya sendiri, dan rekeningnya bukan
escrow betulan.

Satu milestone satu pencairan, karena itu `OneToOneField`. Nama tahapnya
tidak disalin ke sini melainkan dibaca dari milestone-nya -- dua salinan
nama yang bisa berbeda adalah persis jenis duplikasi yang bikin laporan
tidak bisa dipercaya.

A request the admin rejects (`DITOLAK`) is not replaced by a new row: it
goes back to the owner, is corrected on the same row and resubmitted, the
same pattern as a campaign rejected at review and a milestone rejected by
the surveyor. That is why the `OneToOneField` still holds. The latest
rejection reason lives in `catatan_review`; older ones are not kept.
Rejection never touches the ledger: `Mutation` rows only appear after
`DISETUJUI`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BELUM_DISETUJUI` | - | - |
| `STATUS_CHOICES` | - | - |
| `boleh_diinstruksikan` | - | Sudah boleh dikirim ke kustodian? |
| `boleh_diubah` | - | May the requester still edit the amount, date, and note? |
| `campaign` | - | Campaign tempat pencairan ini berada, lewat milestone-nya. |
| `catatan` | - | - |
| `catatan_review` | - | - |
| `menunggu_kustodian` | - | - |
| `milestone` | - | - |
| `nominal` | - | - |
| `status` | - | - |
| `tanggal` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class shipfund.models.Document`

```python
class Document
```

**Bases:** `models.Model`

Satu berkas bukti, digantung ke hal yang dibuktikannya.

Yang mencegah modul dokumen jadi satu keranjang berisi macam-macam berkas
bukan banyaknya pilihan kategori, melainkan **kategorinya menentukan ke mana
berkas itu menempel**. Bukti milestone yang digantung ke campaign kehilangan
satu-satunya hal yang membuatnya berarti: milestone mana yang ia buktikan.
Foto las lambung yang berdiri sendiri di daftar dokumen proyek tidak bisa
dipakai memverifikasi apa pun.

Karena itu tiap kategori menyebut satu induk wajib (`INDUK`), satu scope
yang mengizinkan mengunggahnya (`PENGUNGGAH`), dan apakah investor boleh
melihatnya (`TERLIHAT_INVESTOR`). Tiga kolom induk yang nullable di bawah
biasanya pertanda desain malas; di sini ia dijaga `clean()` yang menuntut
persis satu terisi dan induknya cocok dengan kategorinya, jadi baris yang
menggantung tanpa induk tidak bisa tersimpan.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BOLEH_DISUNTING` | - | - |
| `INDUK` | - | - |
| `KATEGORI_CHOICES` | - | - |
| `PENGUNGGAH` | - | - |
| `TERLIHAT_INVESTOR` | - | - |
| `berkas` | - | - |
| `boleh_disunting` | - | Berkas ini masih boleh dibereskan atau dihapus pengunggahnya? |
| `campaign` | - | - |
| `diunggah_oleh` | - | - |
| `diunggah_pada` | - | - |
| `investor` | - | - |
| `judul` | - | - |
| `kategori` | - | - |
| `milestone` | - | - |
| `terlihat_investor` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `may_be_read_by` | Whether `user` may open this file through the media route. |

##### `clean`

```python
def clean()
```

##### `may_be_read_by`

```python
def may_be_read_by(user)
```

Whether `user` may open this file through the media route.

The route takes this answer instead of its per-app check, so it starts
from that check. KYC files are one person's identity documents and
financial proof names amounts placed by individual people: besides
ShipFund access, KYC needs the review desk (and is also open to its
owner) and financial proof needs whoever uploads it. Files that hang off
a campaign follow that campaign's own visibility, so a campaign nobody
has been offered keeps its files closed.

### `class shipfund.models.FixedReturnScheme`

```python
class FixedReturnScheme
```

**Bases:** `Scheme`

Imbal hasil tetap. Untung-rugi proyek jadi urusan PT PAL.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HITUNG` | - | - |
| `perhitungan` | - | - |
| `rate_tetap` | - | - |

### `class shipfund.models.HoldingAccount`

```python
class HoldingAccount
```

**Bases:** `models.Model`

Rekening escrow satu campaign, di bank kustodian.

**Rekening ini bukan milik PT PAL,** dan itu bukan keterangan tambahan
melainkan seluruh gunanya. Uang investor yang duduk di rekening penerbitnya
sendiri tidak diamankan apa pun selain janji; yang membuatnya escrow adalah
penerbitnya cuma bisa mengirim instruksi, dan pihak lain yang memegang
kuncinya. Karena itu tidak ada satu pun jalur di repo ini yang menambah atau
mengurangi :attr:`saldo` secara langsung -- lihat `escrow._setel_saldo`,
yang selalu menghitungnya ulang dari baris `Mutation` yang sudah
dikonfirmasi kustodian.

Sebelumnya kelas ini bernama rekening penampung dan memang cuma catatan:
`DisburseView` mengurangi saldonya sendiri atas satu klik orang PT PAL,
dalam transaksi yang sama dengan yang menandai pencairannya selesai. Bentuk
itu masih hidup di `escrow/views.py` milik PICM, dan ia contoh yang berguna
justru karena namanya sudah escrow sementara perilakunya belum.

Nama kelasnya dipertahankan supaya tidak bertabrakan pembicaraan dengan app
`escrow` tersebut; yang dibaca pengguna situs tetap "escrow account".

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bank` | - | - |
| `campaign` | - | - |
| `dana_diinstruksikan` | - | Yang sudah diinstruksikan keluar tapi belum dieksekusi kustodian. |
| `dana_masuk_diinstruksikan` | - | Yang sudah diumumkan masuk tapi belum dikonfirmasi kustodian. |
| `dana_tersedia` | - | Yang masih bebas dipakai, **menurut catatan kami**. |
| `dibuat_pada` | - | - |
| `kustodian` | - | - |
| `nomor_rekening` | - | - |
| `saldo` | - | - |
| `terpasang` | - | Sudah punya rekening di kustodian? |

### `class shipfund.models.Investor`

```python
class Investor
```

**Bases:** `models.Model`

Profil pemodal. Satu user, satu profil.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `KYC_CHOICES` | - | - |
| `KYC_NEEDS_DOCUMENT` | - | - |
| `TIPE_CHOICES` | - | - |
| `bank_tujuan` | - | - |
| `bisa_dibayar` | - | Punya alamat pulang untuk imbal hasil dan pokoknya? |
| `boleh_menempatkan` | - | - |
| `dibuat_pada` | - | - |
| `has_kyc_document` | - | Did this investor upload anything an administrator can verify? |
| `kyc` | - | - |
| `nama` | - | - |
| `nama_pemilik_rekening` | - | - |
| `rekening_tujuan` | - | - |
| `tipe` | - | - |
| `user` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean_fields` | - |

##### `clean_fields`

```python
def clean_fields(exclude=None)
```

### `class shipfund.models.Milestone`

```python
class Milestone
```

**Bases:** `models.Model`

Satu tahap fisik pembangunan kapal.

Dipisah dari :class:`Disbursement`; sebelum ini keduanya satu tabel dan
halaman penerbit menyebut baris pencairan sebagai "milestone". Yang memaksa
pisah adalah masuknya surveyor sebagai pemakai: tahap fisik punya siklus
yang tidak dimiliki uang -- ia dilaporkan orang produksi, diperiksa
surveyor, bisa ditolak, lalu diajukan ulang. Pencairan cuma menunggu
tahapnya lolos. (An admin rejecting a disbursement judges the request for
money, its amount and date, not the work, and leaves the milestone alone.)

Selama keduanya satu baris, "dana sudah cair" dan "pekerjaannya sudah
diperiksa" tidak punya cara untuk berbeda, padahal justru selisih itu yang
ingin dilihat investor.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `SEBELUM_SURVEYOR` | - | - |
| `STATUS_CHOICES` | - | - |
| `aktual_mulai` | - | - |
| `aktual_selesai` | - | - |
| `bobot_persen` | - | - |
| `boleh_diajukan` | - | Tahapnya boleh dikirim ke surveyor sekarang? |
| `boleh_dicairkan` | - | Pencairan dananya sah diajukan hanya setelah tahapnya lolos surveyor. |
| `boleh_diperiksa` | - | Surveyor boleh memutuskan tahap ini sekarang? |
| `bukti_masih_disusun` | - | Bukti tahap ini masih berkas kerja produksi, belum bahan pemeriksaan? |
| `campaign` | - | - |
| `can_request_disbursement` | - | Its funds can be requested now: verified, no request yet, campaign not cancelled. |
| `catatan_surveyor` | - | - |
| `deskripsi` | - | - |
| `dibuat_pada` | - | - |
| `dipegang_produksi` | - | Tahapnya sedang berada di tangan orang produksi? |
| `diubah_pada` | - | - |
| `diverifikasi_oleh` | - | - |
| `diverifikasi_pada` | - | - |
| `kekurangan_untuk_diajukan` | - | Kalimat yang menyebut apa yang belum pantas dikirim ke surveyor. |
| `nama` | - | - |
| `progres_boleh_diubah` | - | Angka kemajuannya masih boleh disunting produksi? |
| `progres_persen` | - | - |
| `rejection_note` | - | The surveyor's note while the stage sits rejected, '' otherwise. |
| `rencana_boleh_diubah` | - | Nama, bobot, dan tanggal rencananya masih boleh disunting? |
| `rencana_mulai` | - | - |
| `rencana_selesai` | - | - |
| `status` | - | - |
| `terlambat` | - | Rencana selesainya sudah lewat tapi tahapnya belum diverifikasi. |
| `urutan` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class shipfund.models.MinimumReturnScheme`

```python
class MinimumReturnScheme
```

**Bases:** `Scheme`

Bagi hasil yang imbal hasilnya tidak turun di bawah satu lantai.

Turunan `Scheme` langsung, bukan turunan `ProfitSharingScheme`, walau
keduanya sama-sama memakai nisbah. Multi-table inheritance menyimpan tiap
lapis di tabelnya sendiri, jadi mewarisinya berarti tiap baris skema ini
duduk di tiga tabel dan tiap pembacaannya dua join -- ongkos yang dibayar
terus-menerus demi satu kolom yang tidak sampai sepuluh karakter. Di sisi
rumusnya pewarisan itu tetap ada dan memang berguna: `hitung.BagiHasilBerlantai`
turunan `hitung.BagiHasil`, dan di sana tidak ada tabel yang ikut.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HITUNG` | - | - |
| `imbal_minimum` | - | - |
| `nisbah_investor` | - | - |
| `perhitungan` | - | - |

### `class shipfund.models.Mutation`

```python
class Mutation
```

**Bases:** `models.Model`

Satu baris di ledger rekening escrow.

Dua hal membedakannya dari versi sebelumnya, dan dua-duanya inti escrow:

- **Ia punya status.** Baris yang lahir DIINSTRUKSIKAN belum menggerakkan
  saldo apa pun; ia cuma pesan yang sudah dikirim ke kustodian. Yang
  menggerakkan saldo cuma baris TEREKSEKUSI. Selama keduanya tidak
  dibedakan, "PT PAL sudah minta uangnya cair" dan "uangnya sudah cair"
  tidak punya cara untuk berbeda -- padahal justru selisih itu yang ingin
  dilihat investor, dan justru selisih itu yang membuat sebuah rekening
  layak disebut escrow.
- **Ia menyebut apa yang diselesaikannya.** Tiga kolom induk yang nullable
  biasanya pertanda desain malas, dan di sini polanya sengaja disamakan
  dengan :class:`Document`: `clean()` menuntut persis satu terisi dan
  induknya cocok dengan `jenis`. Mutasi yang menggantung tanpa induk tidak
  bisa tersimpan, jadi tiap rupiah yang bergerak selalu bisa ditunjuk
  sebabnya -- yang mana yang dibayar, milestone mana yang dicairkan.

  PENDANAAN satu-satunya yang dikecualikan, dan pengecualiannya bukan
  kelonggaran: yang didanai rekeningnya sendiri. PT PAL mengirim satu
  transfer supaya kustodian punya dana untuk membayar kewajiban, dan
  transfer itu tidak menyelesaikan satu order, satu pencairan, atau satu
  baris jadwal -- ia menutup semuanya sekaligus. Menempelkannya ke salah
  satu dari ketiganya berarti satu transfer harus dipecah jadi sepuluh
  baris yang tidak pernah ada di rekening koran kustodian, padahal
  rekonsiliasi justru bekerja dengan mencocokkan baris per baris.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `INDUK` | - | - |
| `JENIS_CHOICES` | - | - |
| `MASUK` | - | - |
| `STATUS_CHOICES` | - | - |
| `dibuat_pada` | - | - |
| `jadwal` | - | - |
| `jenis` | - | - |
| `keterangan` | - | - |
| `menambah` | - | - |
| `metode` | - | - |
| `nominal` | - | - |
| `order` | - | - |
| `pencairan` | - | - |
| `referensi` | - | - |
| `rekening` | - | - |
| `status` | - | - |
| `tanggal` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `saldo_tereksekusi` | Saldo rekening ini menurut baris yang sudah dieksekusi kustodian. |

##### `clean`

```python
def clean()
```

##### `saldo_tereksekusi`

```python
def saldo_tereksekusi(rekening)
```

Saldo rekening ini menurut baris yang sudah dieksekusi kustodian.

Baris DIINSTRUKSIKAN sengaja tidak ikut: uangnya masih ada di rekening
sampai kustodian benar-benar memindahkannya, dan mengurangkannya lebih
awal membuat halaman menampilkan saldo yang tidak dimiliki siapa pun.

### `class shipfund.models.Notification`

```python
class Notification
```

**Bases:** `models.Model`

Satu pemberitahuan untuk satu orang.

Hanya in-app; tidak ada email yang menyusul. Alasannya bukan kepraktisan
melainkan sebuah jawaban yang sudah diberikan ke laporan pentest, dan
penjelasan lengkapnya di `notifications.py` -- berkas yang sebaiknya dibaca
lebih dulu oleh siapa pun yang berniat menambahkan pengiriman email.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `dibaca` | - | - |
| `dibuat_pada` | - | - |
| `judul` | - | - |
| `penerima` | - | - |
| `pesan` | - | - |
| `repeat_key` | - | - |
| `url` | - | - |

### `class shipfund.models.Order`

```python
class Order
```

**Bases:** `models.Model`

Satu penempatan dana oleh satu investor di satu campaign.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `SUDAH_DISETOR` | - | - |
| `bank_setor` | - | - |
| `belum_dibayar` | - | - |
| `campaign` | - | - |
| `dibuat_pada` | - | - |
| `investor` | - | - |
| `lunas_penuh` | - | Tiap baris jadwal order ini sudah dibayar? |
| `masih_menunggu_setoran` | - | Setoran untuk order ini masih boleh dibukukan? |
| `menunggu_dana` | - | - |
| `nominal` | - | - |
| `porsi_persen` | - | - |
| `status` | - | - |
| `sudah_dibayar` | - | - |
| `tanggal` | - | - |
| `va_number` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `terbitkan_jadwal` | Cetak baris-baris pembayaran untuk order ini. |

##### `terbitkan_jadwal`

```python
def terbitkan_jadwal()
```

Cetak baris-baris pembayaran untuk order ini.

Dipanggil eksplisit, bukan dari `save()`: menerbitkan jadwal adalah
kejadian tersendiri yang ingin terlihat di kode pemanggilnya, dan
`save()` yang diam-diam membuat sembilan baris lain bikin seed dan test
sulit dibaca.

### `class shipfund.models.PaymentSchedule`

```python
class PaymentSchedule
```

**Bases:** `models.Model`

Satu baris pembayaran: kapan, berapa, pokok atau imbal hasil.

Bentuknya sama untuk ketiga skema. Yang membedakan `indikasi`: pada bagi
hasil nominalnya dihitung dari laba rencana dan bisa meleset, pada imbal
tetap ia pasti. Template membaca flag ini, bukan menyimpulkan sendiri dari
nama skema.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `JENIS_CHOICES` | - | - |
| `STATUS_CHOICES` | - | - |
| `dibayar_pada` | - | - |
| `indikasi` | - | - |
| `jatuh_tempo` | - | - |
| `jenis` | - | - |
| `nominal` | - | - |
| `order` | - | - |
| `status` | - | - |
| `urutan` | - | - |

### `class shipfund.models.ProfitSharingScheme`

```python
class ProfitSharingScheme
```

**Bases:** `Scheme`

Mudharabah. Yang disepakati nisbahnya, bukan nominalnya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HITUNG` | - | - |
| `nisbah_investor` | - | - |
| `perhitungan` | - | - |

### `class shipfund.models.Scheme`

```python
class Scheme
```

**Bases:** `models.Model`

Cara imbal hasil sebuah campaign dihitung.

Basis multi-table; yang konkret turunannya, dan tiap turunan memuat persis
parameter yang dipakai rumusnya sendiri. Parameter itu sebelumnya kolom
tanpa syarat di `Campaign` -- ketiganya terisi di setiap campaign walau
hanya sebagian yang dipakai skema terpilihnya. Bentuk itu tidak punya tempat
untuk menuliskan rentang sah sebuah parameter, karena "nisbah itu 0 sampai
100" benar untuk skema yang memakainya dan tidak berarti apa-apa untuk yang
tidak; nisbah 150 karena itu bisa tersimpan tanpa satu pun keluhan.

Sesudah dipecah, kombinasi yang tidak punya arti -- rate tetap pada akad
bagi hasil -- tidak punya kolom untuk ditempati, bukan sekadar tertolak
validator.

Rumusnya sendiri tidak tinggal di sini melainkan di `calculations`, yang
tidak mengimpor Django sama sekali. Yang disediakan tiap turunan cuma
`perhitungan`: kembarannya di sana, terisi angka miliknya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HITUNG` | - | - |
| `dibuat_pada` | - | - |
| `konkret` | - | Baris turunannya. Query pada `Scheme` mengembalikan baris basis, dan |
| `perhitungan` | - | Kembaran baris ini di `calculations`, terisi parameternya. |
| `tipe` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

## `shipfund.views`

Halaman ShipFund.

View di sini sengaja tipis: tidak ada satu pun rumus imbal hasil yang ditulis
ulang di berkas ini. Semuanya lewat `calculations`, yang ditest terpisah. Yang
dikerjakan view cuma mengambil parameter, memanggilnya, dan menyerahkan
hasilnya ke template.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CampaignCancelView` | Admin membatalkan campaign, dan dana investornya diinstruksikan pulang. |
| `CampaignCreateView` | - |
| `CampaignDetailView` | - |
| `CampaignFormView` | Menerbitkan campaign, atau menyuntingnya. |
| `CampaignReviewView` | Admin menyetujui atau menolak satu campaign. |
| `CampaignSubmitView` | Project owner mengajukan campaign draft ke meja admin. |
| `CampaignUpdateView` | - |
| `CatalogView` | - |
| `DisburseView` | Meminta kustodian mencairkan dana atas satu milestone yang lolos surveyor. |
| `DisbursementApproveView` | Admin menyetujui satu pengajuan pencairan. |
| `DisbursementCreateView` | Mengajukan pencairan dana atas satu milestone yang sudah lolos. |
| `DisbursementRejectView` | Admin rejects one disbursement request, with a required reason. |
| `DisbursementUpdateView` | Correct a disbursement request the admin has not approved yet. |
| `DocumentDeleteView` | Menghapus satu bukti yang belum sampai ke surveyor, berikut berkasnya. |
| `DocumentUpdateView` | Membetulkan satu bukti yang belum sampai ke surveyor: judulnya, berkasnya. |
| `DocumentUploadView` | Unggah satu berkas ke tempat yang membuktikannya. |
| `EscrowSimulatorView` | Memicu kabar kustodian dari layar, untuk hari demo. |
| `EscrowWebhookView` | Kabar dari kustodian: setoran mendarat, instruksi dieksekusi, atau ditolak. |
| `FundEscrowView` | Mengumumkan dana dari PT PAL yang akan mengisi rekening escrow campaign. |
| `IssuerView` | Sisi PT PAL: dana yang masuk, pencairan, dan kewajiban ke investor. |
| `KycView` | Admin menetapkan status KYC seorang investor. |
| `MarkPaidView` | Meminta kustodian membayarkan satu kewajiban ke investor. |
| `MilestonePlanView` | Project owner merencanakan satu tahap fisik pada campaign miliknya. |
| `MilestoneProgresView` | Orang produksi memperbarui kemajuan satu tahap, lalu mengajukannya. |
| `MilestoneReorderView` | Menukar sebuah tahap dengan tetangganya di daftar. |
| `MilestoneUpdateView` | Membetulkan rencana satu tahap: namanya, bobotnya, tanggalnya. |
| `MilestoneVerifyView` | Surveyor memeriksa satu tahap, lalu meloloskan atau menolaknya. |
| `NotificationListView` | Kotak pemberitahuan milik user yang sedang login. |
| `NotificationReadView` | Tandai satu pemberitahuan terbaca, lalu ikuti tautannya. |
| `PayoutAccountView` | Investor mengisi rekening tujuan imbal hasil dan pokoknya. |
| `PersonaSwitchView` | Berpindah persona saat demo. Tidak ada di produk. |
| `PlaceFundsView` | Investor menempatkan dana di satu campaign. |
| `PortfolioView` | Portofolio satu investor: penempatan dananya, jadwal, dan yang diterima. |
| `RegisterView` | Pendaftaran investor. |
| `ReviewQueueView` | Empat antrean yang menunggu keputusan, semuanya di satu halaman. |

| Function | Ringkasan |
| :--- | :--- |
| `boleh_membereskan` | `pelaku` yang membereskan berkas berkategori itu? |
| `bukti_yang_boleh_dibereskan` | Dokumen `pk`, hanya kalau sudut pandang ini masih boleh membereskannya. |
| `investor_saat_ini` | Investor yang sedang dilihat halaman ini. |
| `kembali_ke` | Alamat tujuan sesudah sebuah POST, hanya kalau ia masih di situs ini. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `JANGKAR_MILESTONE` | - | - |
| `REJECTION_NEEDS_NOTE` | - | - |

### `class shipfund.views.CampaignCancelView`

```python
class CampaignCancelView
```

**Bases:** `ButuhIzin`, `View`

Admin membatalkan campaign, dan dana investornya diinstruksikan pulang.

Ini ujung ketiga siklus hidup campaign, dan satu-satunya yang mengembalikan
uang. Bentuknya tetap jalur dua langkah yang sama dengan pencairan dan
pembayaran: yang terbit di sini instruksi per penempatan, dan tiap order
baru berstatus DIKEMBALIKAN saat kustodian mengabarkan eksekusinya.

**Campaign-nya sendiri berpindah ke BATAL sekarang juga, tidak menunggu
kustodian.** Keduanya keputusan yang berbeda pemiliknya: membatalkan
penawaran keputusan PT PAL, memindahkan uang keputusan kustodian. Menunda
status batalnya sampai seluruh refund mendarat berarti campaign yang sudah
dibatalkan tetap menerima penempatan dana baru selama refund itu berjalan --
dan yang menutup pintu itu justru status ini.

Scope meja review saja, bukan scope Issuer Desk: yang membatalkan bukan
yang menerbitkan, dengan alasan yang sama yang membuat penerbitan campaign
lewat meja review.

Alasannya wajib, dan tercatat di `catatan_review` berikut siapa yang
memutuskannya dan kapan -- jejak yang sama yang dipakai persetujuan dan
penolakan campaign. Alasan itu yang dibaca investor di kabar pengembalian
dananya dan di halaman campaign-nya sesudahnya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.CampaignCreateView`

```python
class CampaignCreateView
```

**Bases:** `CampaignFormView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `judul_halaman` | - | - |

### `class shipfund.views.CampaignDetailView`

```python
class CampaignDetailView
```

**Bases:** `DetailView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `queryset` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_object` | Campaign yang diminta, kalau ia memang boleh dibaca dari luar. |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_object`

```python
def get_object(queryset=None)
```

Campaign yang diminta, kalau ia memang boleh dibaca dari luar.

Alamat halaman ini berurutan dan bisa diketik siapa saja, jadi
menyaring katalognya saja tidak menutup apa pun: campaign yang
dikembalikan meja review tetap terbuka lengkap dengan target dana dan
tabel imbal hasilnya, dan yang membacanya tidak punya cara tahu bahwa
yang dibacanya bukan penawaran.

Yang dijaga di sini bukan satu kemampuan melainkan sisi: sisi PT PAL
memang mengerjakan campaign yang belum terbuka -- itu justru
pekerjaannya.

### `class shipfund.views.CampaignFormView`

```python
class CampaignFormView
```

**Bases:** `ButuhIzin`, `View`

Menerbitkan campaign, atau menyuntingnya.

Bukan `CreateView`/`UpdateView` lagi, dan sebabnya di modelnya: parameter
imbal hasil tinggal di turunan `Scheme`, jadi satu halaman menyimpan dua
baris di dua tabel. `ModelFormMixin` dibangun untuk satu form dan satu
objek; memasang yang kedua di dalamnya berarti menimpa `get_form`,
`form_valid`, dan `get_context_data` sekaligus sampai yang tersisa dari
kelas asalnya tinggal namanya. `PaketCampaignForm` yang memegang pasangan
itu, dan view-nya tinggal memanggil `is_valid()` dan `simpan()`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |
| `judul_halaman` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `boleh_status` | Status campaign-nya boleh dipilih sendiri di form ini? |
| `get` | - |
| `objek` | Campaign yang sedang disunting, atau `None` untuk yang baru. |
| `post` | - |
| `render` | - |

##### `boleh_status`

```python
def boleh_status()
```

Status campaign-nya boleh dipilih sendiri di form ini?

Cuma yang duduk di meja review. Untuk penerbitnya status berpindah lewat
alurnya -- diajukan, lalu disetujui atau ditolak di meja review -- dan
alasan lengkapnya di `CampaignForm.__init__`.

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `objek`

```python
def objek()
```

Campaign yang sedang disunting, atau `None` untuk yang baru.

##### `post`

```python
def post(request, *args, **kwargs)
```

##### `render`

```python
def render(paket)
```

### `class shipfund.views.CampaignReviewView`

```python
class CampaignReviewView
```

**Bases:** `ButuhIzin`, `View`

Admin menyetujui atau menolak satu campaign.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.CampaignSubmitView`

```python
class CampaignSubmitView
```

**Bases:** `ButuhIzin`, `View`

Project owner mengajukan campaign draft ke meja admin.

Gerbang ini yang menegakkan aturan-aturan yang baru punya arti kalau
seluruh daftar tahap dibaca sekaligus. Selama rencananya masih disusun,
daftar yang belum utuh adalah keadaan normal, jadi yang menahannya tombol
ini dan bukan form tiap tahap; alasan lengkapnya di
`Campaign.rencana_belum_utuh`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.CampaignUpdateView`

```python
class CampaignUpdateView
```

**Bases:** `CampaignFormView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `judul_halaman` | - | - |

### `class shipfund.views.CatalogView`

```python
class CatalogView
```

**Bases:** `ListView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_queryset` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_queryset`

```python
def get_queryset()
```

### `class shipfund.views.DisburseView`

```python
class DisburseView
```

**Bases:** `ButuhIzin`, `View`

Meminta kustodian mencairkan dana atas satu milestone yang lolos surveyor.

**Yang dikerjakan view ini mengirim instruksi, bukan memindahkan uang.**
Saldo escrow tidak berubah sedikit pun di sini; ia bergerak saat kustodian
mengabarkan instruksinya sudah dieksekusi, dan yang mengerjakannya
`escrow.catat_eksekusi`. Sebelum pemisahan ini ada, satu klik di halaman
ini menandai `CAIR` sekaligus mengurangi saldo -- yang artinya penerbitnya
memindahkan uang investor atas keputusannya sendiri.

`AppAccessMiddleware` does not guard this route on its own, and the reason
is written down so the guard is not dropped again: the middleware answers
"may this person open the shipfund module?", and for the `investor` role
the answer is yes, with write access, because it holds `shipfund` at
`delete`, not `view`. Without the `izin` line below, one POST from any
investor account is enough to disburse money; hiding the button in the
template stops nothing.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.DisbursementApproveView`

```python
class DisbursementApproveView
```

**Bases:** `ButuhIzin`, `View`

Admin menyetujui satu pengajuan pencairan.

Ini langkah yang sebelumnya tidak ada, dan yang hilang bersamanya mata
kedua: `DisbursementCreateView` dan `DisburseView` dua-duanya dipegang
penyusun campaign, jadi orang yang sama mengajukan pencairan dan menekan
tombol yang mengirimkannya ke kustodian. Uang investor keluar dari escrow atas
keputusan satu orang, dan status `DISETUJUI` yang sudah terdaftar di
`Disbursement.STATUS_CHOICES` tidak pernah disetel siapa pun.

Its counterpart is `DisbursementRejectView`. The owner can edit a request
until it is approved (`DisbursementUpdateView`), so what gets approved must
be the amount the admin actually read: the queue posts back the amount it
showed, and the status only moves through an UPDATE conditioned on that
same status and amount.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.DisbursementCreateView`

```python
class DisbursementCreateView
```

**Bases:** `ButuhIzin`, `CreateView`

Mengajukan pencairan dana atas satu milestone yang sudah lolos.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `izin` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `dispatch` | - |
| `form_valid` | - |
| `get` | - |
| `get_context_data` | - |
| `get_form_kwargs` | - |
| `get_success_url` | - |
| `post` | - |

##### `dispatch`

```python
def dispatch(request, *args, **kwargs)
```

##### `form_valid`

```python
def form_valid(form)
```

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class shipfund.views.DisbursementRejectView`

```python
class DisbursementRejectView
```

**Bases:** `ButuhIzin`, `View`

Admin rejects one disbursement request, with a required reason.

The row is neither deleted nor replaced: it goes back to the owner as
`DITOLAK`, is corrected through `DisbursementUpdateView`, and saving it
resubmits it. The milestone is untouched (the request for money is
rejected, not the work), and so is the ledger: no instruction exists
before `DISETUJUI`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.DisbursementUpdateView`

```python
class DisbursementUpdateView
```

**Bases:** `ButuhIzin`, `UpdateView`

Correct a disbursement request the admin has not approved yet.

Counterpart of `DisbursementCreateView`: same roles, same form. Open while
`Disbursement.boleh_diubah` holds (still `DIAJUKAN`, or `DITOLAK` and being
corrected). Saving a `DITOLAK` request resubmits it.

It saves with an UPDATE conditioned on the status, not `form.save()`: the
admin can approve between this page loading and being posted, and a plain
`save()` would turn that `DISETUJUI` back into `DIAJUKAN` with an amount
the admin never read.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `izin` | - | - |
| `model` | - | - |
| `queryset` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_valid` | - |
| `get` | - |
| `get_context_data` | - |
| `get_form_kwargs` | - |
| `get_success_url` | - |
| `post` | - |

##### `form_valid`

```python
def form_valid(form)
```

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class shipfund.views.DocumentDeleteView`

```python
class DocumentDeleteView
```

**Bases:** `View`

Menghapus satu bukti yang belum sampai ke surveyor, berikut berkasnya.

Berkasnya ikut dihapus dari storage, bukan cuma barisnya: baris yang hilang
sementara berkasnya tetap terbuka di media/ membuat "dihapus" di layar
berbeda dengan "dihapus" di server, dan yang dipercaya penggunanya yang di
layar.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.DocumentUpdateView`

```python
class DocumentUpdateView
```

**Bases:** `View`

Membetulkan satu bukti yang belum sampai ke surveyor: judulnya, berkasnya.

Halaman tersendiri, bukan modal di halaman progres, karena isian berkas yang
sudah terisi punya keadaan yang harus terlihat: mengganti berkas dan
membiarkan berkas lama adalah dua hal berbeda, dan bedanya cuma terbaca
kalau nama berkas yang sekarang tertulis di sebelah isiannya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `post` | - |
| `render` | - |

##### `get`

```python
def get(request, pk)
```

##### `post`

```python
def post(request, pk)
```

##### `render`

```python
def render(dokumen, form)
```

### `class shipfund.views.DocumentUploadView`

```python
class DocumentUploadView
```

**Bases:** `View`

Unggah satu berkas ke tempat yang membuktikannya.

Kategori dan induknya datang dari URL, bukan dari isian: halaman milestone
tahu ini bukti milestone dan tahu milestone mana. Yang boleh mengunggah
tiap kategori dibaca dari `Document.PENGUNGGAH`, jadi menambah kategori
baru tidak menuntut satu pun `if` tambahan di berkas ini.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, kategori, pk)
```

### `class shipfund.views.EscrowSimulatorView`

```python
class EscrowSimulatorView
```

**Bases:** `ButuhIzin`, `View`

Memicu kabar kustodian dari layar, untuk hari demo.

Ini satu-satunya bagian modul escrow yang tidak akan ikut ke produksi, dan
ia menolak dirinya sendiri di sana: kalau kustodian yang terpasang bukan
simulasi, view ini 403 sebelum melihat isi request. Penjaganya karena itu
dua lapis dan bukan satu -- scope simulator, lalu backend yang sedang dipakai.

Tanpa view ini demo tidak punya cara memperagakan jalur dua langkah: yang
terlihat penonton cuma pencairan yang menggantung di "sent to custodian"
tanpa pernah selesai, dan kesan yang tertinggal adalah alurnya rusak.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `class shipfund.views.EscrowWebhookView`

```python
class EscrowWebhookView
```

**Bases:** `View`

Kabar dari kustodian: setoran mendarat, instruksi dieksekusi, atau ditolak.

Satu-satunya pintu masuk yang boleh menggerakkan saldo escrow. Ia sengaja
tidak mengenal sesi login: yang memanggilnya mesin, bukan orang, dan yang
membuktikan identitasnya rahasia bersama di header -- bukan cookie.

`csrf_exempt` karena itu, dan bukan karena kemudahan. Yang menggantikan
perlindungan CSRF di sini `SHIPFUND_ESCROW_WEBHOOK_SECRET`, dan **rahasia
yang kosong menolak semua panggilan**: endpoint yang memindahkan uang tidak
boleh terbuka hanya karena setelannya belum diisi. Arah default yang
kebalikannya -- "belum dikonfigurasi berarti terima saja" -- adalah cara
paling mudah lingkungan staging jadi bisa mencairkan dana produksi.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `class shipfund.views.FundEscrowView`

```python
class FundEscrowView
```

**Bases:** `ButuhIzin`, `View`

Mengumumkan dana dari PT PAL yang akan mengisi rekening escrow campaign.

Peran dan bentuknya sama dengan dua view uang di atasnya: yang terbit
instruksi, dan saldonya baru bergerak saat kustodian mengabarkan uangnya
benar-benar mendarat. Bedanya cuma arah -- di sini uang masuk.

Kenapa jalurnya perlu ada sama sekali: satu-satunya uang yang pernah masuk
ke rekening escrow adalah setoran investor, sementara yang dikembalikan
kepadanya pokok yang sama ditambah imbal hasil. Selisihnya datang dari
hasil kapalnya, di luar aplikasi ini, dan tanpa jalur ini `MarkPaidView` di
atas menolak kewajiban terakhir tiap campaign -- dengan benar, karena
saldonya memang tidak cukup.

Nominalnya diketik, bukan diturunkan dari kewajiban yang terjadwal. Berapa
yang dikirim keputusan treasury PT PAL: satu transfer boleh menutup
beberapa kewajiban sekaligus, atau baru sebagian. Halaman Issuer Desk
menghitungkan kekurangannya sebagai isian awal, dan itu saran -- bukan
besaran yang dipaksakan.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.IssuerView`

```python
class IssuerView
```

**Bases:** `ButuhIzin`, `TemplateView`

Sisi PT PAL: dana yang masuk, pencairan, dan kewajiban ke investor.

Penjaganya bukan kerapian tampilan. Halaman ini menyebut nama tiap investor
berikut nominal penempatannya dan jadwal kewajiban yang jatuh tempo
untuknya; sebelum `ButuhIzin` dipasang, satu investor yang mengetik URL-nya
membaca portofolio seluruh investor lain.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class shipfund.views.KycView`

```python
class KycView
```

**Bases:** `ButuhIzin`, `View`

Admin menetapkan status KYC seorang investor.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `OWN_PROFILE` | - | - |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.MarkPaidView`

```python
class MarkPaidView
```

**Bases:** `ButuhIzin`, `View`

Meminta kustodian membayarkan satu kewajiban ke investor.

Peran yang sama dengan `DisburseView`, dan bentuknya sama pula: yang
dikirim instruksi, dan barisnya baru berstatus `DIBAYAR` saat kustodian
mengabarkan uangnya sudah pindah. Nama view-nya dipertahankan karena
rutenya sudah dipakai, tapi yang dikerjakannya bukan lagi menandai.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.MilestonePlanView`

```python
class MilestonePlanView
```

**Bases:** `ButuhIzin`, `CreateView`

Project owner merencanakan satu tahap fisik pada campaign miliknya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `izin` | - | - |
| `judul_halaman` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `dispatch` | - |
| `form_valid` | - |
| `get` | - |
| `get_context_data` | - |
| `get_form_kwargs` | - |
| `get_initial` | - |
| `get_success_url` | - |
| `post` | - |

##### `dispatch`

```python
def dispatch(request, *args, **kwargs)
```

##### `form_valid`

```python
def form_valid(form)
```

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_initial`

```python
def get_initial()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class shipfund.views.MilestoneProgresView`

```python
class MilestoneProgresView
```

**Bases:** `ButuhIzin`, `View`

Orang produksi memperbarui kemajuan satu tahap, lalu mengajukannya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `milestone` | - |
| `post` | - |
| `render` | - |

##### `get`

```python
def get(request, pk)
```

##### `milestone`

```python
def milestone(pk)
```

##### `post`

```python
def post(request, pk)
```

##### `render`

```python
def render(tahap, form)
```

### `class shipfund.views.MilestoneReorderView`

```python
class MilestoneReorderView
```

**Bases:** `ButuhIzin`, `View`

Menukar sebuah tahap dengan tetangganya di daftar.

Bertukar tempat, bukan mengetik ulang nomornya. Nomor yang diketik tangan
hampir selalu nomor yang sudah dipakai tahap lain, dan yang dibutuhkan
orangnya toh cuma satu langkah naik atau turun.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.MilestoneUpdateView`

```python
class MilestoneUpdateView
```

**Bases:** `ButuhIzin`, `UpdateView`

Membetulkan rencana satu tahap: namanya, bobotnya, tanggalnya.

Terbatas pada tahap yang belum pernah sampai ke surveyor, dan syaratnya
ditanyakan ke `Milestone.rencana_boleh_diubah` -- jawaban yang sama yang
dipakai halaman campaign memilih menampilkan tombolnya. Yang menolak tetap
view ini: tombol yang tidak dirender bukan kontrol akses.

Ia melayani dua bentuk kiriman, dan sengaja bukan dua view. Halaman form
penuh mengirim seluruh rencana tahapnya; isian bobot yang berdiri di baris
daftar tahap mengirim satu kolom saja dan menyebutkan dirinya lewat
`bagian=bobot`. Gerbang pengajuan menuntut jumlah bobot seluruh tahap
mencapai 100%, dan membetulkan empat baris lewat empat halaman form adalah
cara tercepat membuat orang berhenti membetulkannya -- tapi jalur simpan
kedua berarti dua tempat yang harus sependapat soal aturannya, dan yang
lupa ikut berubah akan menerima data yang ditolak jalur satunya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `BAGIAN_BOBOT` | - | - |
| `form_class` | - | - |
| `hanya_bobot` | - | Kirimannya datang dari isian bobot di baris daftar, bukan dari form penuh? |
| `izin` | - | - |
| `judul_halaman` | - | - |
| `model` | - | - |
| `queryset` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `form_invalid` | Isian di baris daftar memulangkan pesannya ke daftar itu. |
| `form_valid` | - |
| `get` | - |
| `get_context_data` | - |
| `get_form_class` | - |
| `get_form_kwargs` | - |
| `get_success_url` | - |
| `post` | - |

##### `form_invalid`

```python
def form_invalid(form)
```

Isian di baris daftar memulangkan pesannya ke daftar itu.

Merender halaman form penuh untuk kiriman satu kolom akan memindahkan
orangnya ke layar yang tidak ia buka, dengan lima isian lain yang tidak
ia sentuh.

##### `form_valid`

```python
def form_valid(form)
```

##### `get`

```python
def get(request, *args, **kwargs)
```

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_form_class`

```python
def get_form_class()
```

##### `get_form_kwargs`

```python
def get_form_kwargs()
```

##### `get_success_url`

```python
def get_success_url()
```

##### `post`

```python
def post(request, *args, **kwargs)
```

### `class shipfund.views.MilestoneVerifyView`

```python
class MilestoneVerifyView
```

**Bases:** `ButuhIzin`, `View`

Surveyor memeriksa satu tahap, lalu meloloskan atau menolaknya.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |
| `milestone` | - |
| `post` | - |
| `render` | - |

##### `get`

```python
def get(request, pk)
```

##### `milestone`

```python
def milestone(pk)
```

##### `post`

```python
def post(request, pk)
```

##### `render`

```python
def render(tahap, form)
```

### `class shipfund.views.NotificationListView`

```python
class NotificationListView
```

**Bases:** `ListView`

Kotak pemberitahuan milik user yang sedang login.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_queryset` | - |

##### `get_queryset`

```python
def get_queryset()
```

### `class shipfund.views.NotificationReadView`

```python
class NotificationReadView
```

**Bases:** `View`

Tandai satu pemberitahuan terbaca, lalu ikuti tautannya.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.PayoutAccountView`

```python
class PayoutAccountView
```

**Bases:** `ButuhInvestor`, `View`

Investor mengisi rekening tujuan imbal hasil dan pokoknya.

Satu-satunya tempat di modul ini yang menyimpan detail bank milik investor,
dan arahnya cuma keluar: yang disimpan alamat kirim, bukan akses. Tidak ada
satu pun jalur di repo ini yang membaca saldo rekening siapa pun.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `class shipfund.views.PersonaSwitchView`

```python
class PersonaSwitchView
```

**Bases:** `View`

Berpindah persona saat demo. Tidak ada di produk.

Menggantikan pemilih investor yang cuma berdiri di halaman portofolio dan
cuma bisa berpindah antar investor. Alurnya melewati lima pihak, dan yang
perlu diperagakan justru pergantiannya -- surveyor memverifikasi, lalu
layar yang sama dilihat dari sisi investor.

Perpindahannya sendiri tidak menyentuh sesi login sama sekali; alasannya di
docstring `persona.py`.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |
| `tujuan` | Halaman tempat mendarat sesudah persona-nya berganti. |

##### `post`

```python
def post(request)
```

##### `tujuan`

```python
def tujuan(request)
```

Halaman tempat mendarat sesudah persona-nya berganti.

Biasanya halaman yang sedang dibuka. Tapi berpindah sambil berdiri di
halaman yang tidak boleh dilihat persona barunya -- berpindah ke
surveyor dari Issuer Desk, misalnya -- akan mendarat di 403, dan halaman 403
proyek ini tidak memuat header ShipFund: pemilih personanya ikut hilang,
jadi satu klik yang wajar berakhir di jalan buntu yang cuma bisa
dibatalkan tombol back.

Karena itu tujuannya diperiksa lebih dulu. Yang tidak boleh dibuka
dialihkan ke katalog -- satu-satunya halaman modul ini yang terbuka untuk
semua orang -- **berikut keterangannya**. Dialihkan diam-diam sama
buruknya: di tengah demo, halaman yang berpindah sendiri tanpa sebab
terbaca sebagai kerusakan, bukan sebagai aturan yang sedang bekerja.

### `class shipfund.views.PlaceFundsView`

```python
class PlaceFundsView
```

**Bases:** `View`

Investor menempatkan dana di satu campaign.

Bank asal setorannya ikut diambil di sini, dan bawaannya bank tujuan imbal
hasil investornya: rekening yang menerima imbal hasil dan rekening yang
dipakai menyetor pada umumnya satu.

Bawaannya dipasang **di dua tempat**, dan keduanya perlu. Dropdown di
halaman berdiri dengan bank itu sudah terpilih supaya investor melihat
bawaannya sebelum menekan tombol; kalau POST-nya sampai ke sini tanpa
menyebut bank sama sekali -- form lama yang di-cache, skrip pihak lain, tes
yang cuma mengirim nominal -- bawaan yang sama dipasang di server. Yang
dijaga bentuk itu satu hal: tidak ada jalur yang menghasilkan order tanpa
bank asal padahal investornya punya rekening tujuan.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class shipfund.views.PortfolioView`

```python
class PortfolioView
```

**Bases:** `ButuhInvestor`, `TemplateView`

Portofolio satu investor: penempatan dananya, jadwal, dan yang diterima.

Dijaga `ButuhInvestor`, dan sebelumnya tidak. Isinya nominal dan jadwal
penerimaan satu orang, sementara `investor_saat_ini` dulu jatuh ke investor
pertama di database untuk siapa pun yang tidak punya profil -- jadi seorang
surveyor yang membuka halaman ini membaca portofolio orang lain, lengkap.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class shipfund.views.RegisterView`

```python
class RegisterView
```

**Bases:** `View`

Pendaftaran investor.

Open to visitors without an account, who get one. A signed-in account gets
an investor profile attached instead of a second account.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACCOUNT_CREATED` | - | - |
| `PROFILE_ADDED` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `dispatch` | - |
| `get` | - |
| `post` | - |
| `render` | - |

##### `dispatch`

```python
def dispatch(request, *args, **kwargs)
```

##### `get`

```python
def get(request)
```

##### `post`

```python
def post(request)
```

##### `render`

```python
def render(form)
```

### `class shipfund.views.ReviewQueueView`

```python
class ReviewQueueView
```

**Bases:** `ButuhIzin`, `TemplateView`

Empat antrean yang menunggu keputusan, semuanya di satu halaman.

Campaign yang menunggu review, investor yang menunggu verifikasi KYC, tahap
fisik yang menunggu surveyor, dan pencairan yang menunggu persetujuan. Empat
halaman terpisah berarti tiga di antaranya jarang dibuka -- dan yang
tertinggal justru antrean yang paling sepi, yang berarti orang yang menunggu
di sana menunggu paling lama.

**Halaman ini dibuka tiga kemampuan, dan tiap pemegang hanya melihat antrean
miliknya.** Yang meninjau campaign melihat campaign dan investor; yang
menyetujui pencairan melihat permintaannya; yang memeriksa tahap fisik
melihat tahap yang diajukan. Orang yang memegang dua atau tiga kemampuan itu
melihat antrean masing-masing di satu halaman -- tidak ada halaman kedua dan
tidak ada cabang menurut nama pekerjaan. Yang disaring **isinya**, bukan
halamannya: antrean yang bukan haknya tidak ikut disusun di sini, jadi tidak
ada queryset yang terlanjur berjalan lalu disembunyikan template.

Barisnya tidak disaring lagi ke campaign yang surveyor-nya orang ini.
`MilestoneVerifyView` menerima setiap pemegang kemampuan memeriksa untuk
setiap tahap, dan antrean yang lebih sempit dari penjaganya justru bentuk
yang dihindari modul ini: yang disembunyikan tetap bisa dibuka lewat URL,
dan daftar yang berbeda pendapat dengan penjaganya cuma terlihat saat
diklik.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `izin` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `shipfund.views.boleh_membereskan`

```python
def shipfund.views.boleh_membereskan(pelaku, kategori)
```

`pelaku` yang membereskan berkas berkategori itu?

Yang mengunggah sebuah kategori adalah yang membereskannya, jadi jawabannya
dibaca dari `Document.PENGUNGGAH` yang sudah ada dan bukan dari daftar kedua
-- kategori baru karena itu tidak menuntut satu pun `if` tambahan di berkas
ini. Kategori yang pengunggahnya bukan sisi PT PAL (KYC) tidak punya scope
dan dijawab False.

Berdiri sendiri karena dua yang memanggilnya harus sependapat: penjaga di
bawah yang menolak, dan halaman progres yang memilih menampilkan tombolnya.
Daftar kedua yang lupa ikut berubah membuat tombol yang tampil lalu ditolak
403 saat diklik.

### `shipfund.views.bukti_yang_boleh_dibereskan`

```python
def shipfund.views.bukti_yang_boleh_dibereskan(request, pk)
```

Dokumen `pk`, hanya kalau sudut pandang ini masih boleh membereskannya.

Dua penjaga, dan keduanya menolak alih-alih menyembunyikan tombolnya --
alasannya di kepala `access.py`. Yang pertama **izin**, dijawab
`boleh_membereskan` di atas. Yang kedua **keadaan**: berkas yang sudah
diajukan ke surveyor berhenti jadi berkas kerja produksi dan jadi bahan
pemeriksaan orang lain, dan itu ditanyakan ke `Document.boleh_disunting` --
satu tempat yang dipakai template untuk memilih menampilkan tombolnya dan
dipakai di sini untuk menolak orang yang mengetik URL-nya langsung.

### `shipfund.views.investor_saat_ini`

```python
def shipfund.views.investor_saat_ini(request)
```

Investor yang sedang dilihat halaman ini.

Nama lama untuk `persona.investor_terlihat`, dipertahankan karena dipanggil
dari banyak view. Jawabannya satu tempat supaya menu di header, tombol di
halaman campaign, dan penjaga di `ButuhInvestor` tidak bisa berbeda pendapat.

### `shipfund.views.kembali_ke`

```python
def shipfund.views.kembali_ke(request, bawaan)
```

Alamat tujuan sesudah sebuah POST, hanya kalau ia masih di situs ini.

`?kembali=` datang dari markup halaman yang mengirim form-nya, tapi yang
sampai ke sini isi request -- dan request bisa disusun siapa saja. Tanpa
saringan ini, satu tautan yang menembak POST ke rute modul ini bisa
memulangkan orangnya ke situs mana pun, lengkap dengan alamat asal yang
terlihat benar di bilah alamat sampai detik terakhir.
