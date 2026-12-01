# HoldingAccount

Rekening escrow satu campaign, di bank kustodian.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class HoldingAccount
```

## Remarks

**Rekening ini bukan milik PT PAL,** dan itu bukan keterangan tambahan
melainkan seluruh gunanya. Uang investor yang duduk di rekening penerbitnya
sendiri tidak diamankan apa pun selain janji; yang membuatnya escrow adalah
penerbitnya cuma bisa mengirim instruksi, dan pihak lain yang memegang
kuncinya. Karena itu tidak ada satu pun jalur di repo ini yang menambah atau
mengurangi :attr:`saldo` secara langsung -- lihat `escrow._setel_saldo`,
yang selalu menghitungnya ulang dari baris `Mutation` yang sudah
dikonfirmasi kustodian.

Sebelumnya kelas ini bernama rekening penampung dan memang cuma catatan:`DisburseView` mengurangi saldonya sendiri atas satu klik orang PT PAL,
dalam transaksi yang sama dengan yang menandai pencairannya selesai. Bentuk
itu masih hidup di `escrow/views.py` milik PICM, dan ia contoh yang berguna
justru karena namanya sudah escrow sementara perilakunya belum.

Nama kelasnya dipertahankan supaya tidak bertabrakan pembicaraan dengan app`escrow` tersebut; yang dibaca pengguna situs tetap "escrow account".

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bank](attributes/bank.md) | Relasi ForeignKey opsional ke Bank tempat rekening escrow berdiri untuk keperluan transfer dan pencairan. |
| [campaign](attributes/campaign.md) | Relasi OneToOneField ke Campaign pemilik rekening escrow ini. |
| [dana_diinstruksikan](attributes/dana_diinstruksikan.md) | Yang sudah diinstruksikan keluar tapi belum dieksekusi kustodian. |
| [dana_masuk_diinstruksikan](attributes/dana_masuk_diinstruksikan.md) | Yang sudah diumumkan masuk tapi belum dikonfirmasi kustodian. |
| [dana_tersedia](attributes/dana_tersedia.md) | Yang masih bebas dipakai, **menurut catatan kami**. |
| [dibuat_pada](attributes/dibuat_pada.md) | Waktu pembuatan catatan rekening escrow secara otomatis. |
| [kustodian](attributes/kustodian.md) | Nama lembaga kustodian yang memegang kendali atas rekening escrow. |
| [nomor_rekening](attributes/nomor_rekening.md) | Nomor rekening escrow di bank kustodian. |
| [saldo](attributes/saldo.md) | Salinan terakhir saldo rekening escrow berdasarkan mutasi tereksekusi yang dilaporkan kustodian. |
| [terpasang](attributes/terpasang.md) | Sudah punya rekening di kustodian? |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
