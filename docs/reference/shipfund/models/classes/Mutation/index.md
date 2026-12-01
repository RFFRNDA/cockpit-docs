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
| [dibuat_pada](attributes/dibuat_pada.md) | - |
| [INDUK](attributes/INDUK.md) | - |
| [jadwal](attributes/jadwal.md) | - |
| [jenis](attributes/jenis.md) | - |
| [JENIS_CHOICES](attributes/JENIS_CHOICES.md) | - |
| [keterangan](attributes/keterangan.md) | - |
| [MASUK](attributes/MASUK.md) | - |
| [menambah](attributes/menambah.md) | - |
| [metode](attributes/metode.md) | - |
| [nominal](attributes/nominal.md) | - |
| [order](attributes/order.md) | - |
| [pencairan](attributes/pencairan.md) | - |
| [referensi](attributes/referensi.md) | - |
| [rekening](attributes/rekening.md) | - |
| [status](attributes/status.md) | - |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | - |
| [tanggal](attributes/tanggal.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [saldo_tereksekusi](methods/saldo_tereksekusi.md) | Saldo rekening ini menurut baris yang sudah dieksekusi kustodian. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
