# Mutation

Satu baris di ledger rekening escrow.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Mutation
```

## Remarks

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

## Attributes

| Attribute | Description |
| :--- | :--- |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pencatatan baris mutasi ledger secara otomatis. |
| [INDUK](attributes/INDUK.md) | Pemetaan setiap jenis mutasi ke nama field induk wajibnya yaitu order, pencairan, jadwal, atau None untuk PENDANAAN. |
| [jadwal](attributes/jadwal.md) | Relasi ForeignKey opsional ke PaymentSchedule untuk mutasi jenis PEMBAYARAN. |
| [jenis](attributes/jenis.md) | Jenis transaksi mutasi ledger sesuai pilihan pada JENIS_CHOICES. |
| [JENIS_CHOICES](attributes/JENIS_CHOICES.md) | Daftar pilihan jenis mutasi ledger escrow meliputi SETORAN, PENDANAAN, PENCAIRAN, PEMBAYARAN, dan PENGEMBALIAN. |
| [keterangan](attributes/keterangan.md) | Keterangan ringkas mengenai sebab dan tujuan baris mutasi. |
| [MASUK](attributes/MASUK.md) | Frozenset jenis mutasi ('SETORAN', 'PENDANAAN') yang menambah saldo rekening escrow. |
| [menambah](attributes/menambah.md) | Properti yang mengembalikan True apabila jenis mutasi termasuk dalam himpunan MASUK. |
| [metode](attributes/metode.md) | Nama backend kustodian yang memproses mutasi ini sebagaimana tercatat dari EscrowBackend.NAMA. |
| [nominal](attributes/nominal.md) | Jumlah nominal rupiah pada baris mutasi ledger. |
| [order](attributes/order.md) | Relasi ForeignKey opsional ke Order untuk mutasi jenis SETORAN atau PENGEMBALIAN. |
| [pencairan](attributes/pencairan.md) | Relasi ForeignKey opsional ke Disbursement untuk mutasi jenis PENCAIRAN. |
| [referensi](attributes/referensi.md) | Nomor referensi unik dari kustodian per jenis setoran atau instruksi untuk pencocokan Webhook dan rekonsiliasi. |
| [rekening](attributes/rekening.md) | Relasi ForeignKey ke HoldingAccount tempat baris mutasi ledger dibukukan. |
| [status](attributes/status.md) | Status eksekusi baris mutasi di kustodian sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status mutasi escrow yaitu DIINSTRUKSIKAN, TEREKSEKUSI, dan DITOLAK. |
| [tanggal](attributes/tanggal.md) | Tanggal pembukuan instruksi atau eksekusi mutasi. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | Memvalidasi bahwa kolom induk mutasi terisi tepat sesuai ketentuan INDUK untuk jenis-nya serta berada pada campaign yang sama dengan rekening escrow. |
| [saldo_tereksekusi](methods/saldo_tereksekusi.md) | Saldo rekening ini menurut baris yang sudah dieksekusi kustodian. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
