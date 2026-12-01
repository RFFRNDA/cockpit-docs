# dana_tersedia

Yang masih bebas dipakai, **menurut catatan kami**.

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `HoldingAccount`

## Remarks

Saldo dikurangi yang sudah dijanjikan keluar. Angka inilah yang dipakai
setiap tempat yang menanyakan "muat tidak", dari isian yang mengetik
nominalnya sampai langkah yang mengirim instruksinya ke kustodian --
tiga pengurangan yang ditulis sendiri-sendiri akan berpisah begitu satu
di antaranya disunting.

Yang dikurangi :attr:`saldo`, dan itu bukan pembacaan saldo bank
melainkan jumlah perpindahan yang sudah dikabarkan kustodian. Apa pun
yang bergerak di rekening itu tanpa kabar -- biaya administrasi, bunga,
koreksi manual -- tidak ikut terhitung, jadi angka ini bisa melenceng
tanpa ada yang tahu. `EscrowBackend.saldo_dilaporkan` disediakan untuk
membandingkannya ke kustodian, dan selama belum ada yang memanggilnya,
setiap kalimat yang memajang angka ini menyebutkan asalnya.
