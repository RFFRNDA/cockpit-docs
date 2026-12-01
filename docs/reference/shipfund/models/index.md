# shipfund.models

ShipFund: PT PAL sebagai penerbit, investor sebagai pemodal.

## Definition

- **Type:** Module
- **Module:** Shipfund
- **Namespace:** `shipfund.models`

## Remarks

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
dan itu bukan kelebihan kehati-hatian: kedua sisi memakai model yang sama. Satu`ForeignKey` keluar app dari mana pun -- termasuk dari model yang cuma dipakai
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

## Classes

| Class | Description |
| :--- | :--- |
| [Bank](classes/Bank/index.md) | Bank yang bisa dipilih investor, sebagai baris dan bukan `choices`. |
| [Campaign](classes/Campaign/index.md) | Satu proyek PT PAL yang dananya digalang. |
| [Disbursement](classes/Disbursement/index.md) | Pencairan dana dari rekening escrow ke PT PAL, satu per milestone. |
| [Document](classes/Document/index.md) | Satu berkas bukti, digantung ke hal yang dibuktikannya. |
| [FixedReturnScheme](classes/FixedReturnScheme/index.md) | Imbal hasil tetap. Untung-rugi proyek jadi urusan PT PAL. |
| [HoldingAccount](classes/HoldingAccount/index.md) | Rekening escrow satu campaign, di bank kustodian. |
| [Investor](classes/Investor/index.md) | Profil pemodal. Satu user, satu profil. |
| [Milestone](classes/Milestone/index.md) | Satu tahap fisik pembangunan kapal. |
| [MinimumReturnScheme](classes/MinimumReturnScheme/index.md) | Bagi hasil yang imbal hasilnya tidak turun di bawah satu lantai. |
| [Mutation](classes/Mutation/index.md) | Satu baris di ledger rekening escrow. |
| [Notification](classes/Notification/index.md) | Satu pemberitahuan untuk satu orang. |
| [Order](classes/Order/index.md) | Satu penempatan dana oleh satu investor di satu campaign. |
| [PaymentSchedule](classes/PaymentSchedule/index.md) | Satu baris pembayaran: kapan, berapa, pokok atau imbal hasil. |
| [ProfitSharingScheme](classes/ProfitSharingScheme/index.md) | Mudharabah. Yang disepakati nisbahnya, bukan nominalnya. |
| [Scheme](classes/Scheme/index.md) | Cara imbal hasil sebuah campaign dihitung. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [PERSEN](attributes/PERSEN.md) | Daftar validator batas nilai 0 sampai 100 yang dipakai bersama oleh seluruh kolom parameter persentase di modul Shipfund. |
