# Attributes (HoldingAccount)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [bank](bank.md) | - | Relasi ForeignKey opsional ke Bank tempat rekening escrow berdiri untuk keperluan transfer dan pencairan. |
| [campaign](campaign.md) | - | Relasi OneToOneField ke Campaign pemilik rekening escrow ini. |
| [dana_diinstruksikan](dana_diinstruksikan.md) | - | Yang sudah diinstruksikan keluar tapi belum dieksekusi kustodian. |
| [dana_masuk_diinstruksikan](dana_masuk_diinstruksikan.md) | - | Yang sudah diumumkan masuk tapi belum dikonfirmasi kustodian. |
| [dana_tersedia](dana_tersedia.md) | - | Yang masih bebas dipakai, **menurut catatan kami**. |
| [dibuat_pada](dibuat_pada.md) | - | Waktu pembuatan catatan rekening escrow secara otomatis. |
| [kustodian](kustodian.md) | - | Nama lembaga kustodian yang memegang kendali atas rekening escrow. |
| [nomor_rekening](nomor_rekening.md) | - | Nomor rekening escrow di bank kustodian. |
| [saldo](saldo.md) | - | Salinan terakhir saldo rekening escrow berdasarkan mutasi tereksekusi yang dilaporkan kustodian. |
| [terpasang](terpasang.md) | - | Sudah punya rekening di kustodian? |
