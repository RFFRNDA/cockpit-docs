# dana_diinstruksikan

Yang sudah diinstruksikan keluar tapi belum dieksekusi kustodian.

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `HoldingAccount`

## Remarks

Ditampilkan berdampingan dengan saldo karena keduanya menjawab
pertanyaan berbeda: saldo "berapa yang ada", ini "berapa yang sudah
dijanjikan keluar". Uang yang sama terhitung di keduanya sampai
kustodian mengabarkan eksekusinya, dan itu memang keadaannya.

Yang menambah saldo tidak ikut, dan itu bukan penyaringan tambahan
melainkan syarat supaya angkanya menjawab pertanyaannya sendiri.
Instruksi yang arahnya masuk -- dana yang dikirim PT PAL untuk mengisi
rekening ini -- terhitung sebagai janji keluar kalau seluruh baris
DIINSTRUKSIKAN dijumlahkan, dan yang membacanya `MarkPaidView`: uang
yang belum datang malah mengurangi besaran "berapa yang bisa dipakai
membayar".
