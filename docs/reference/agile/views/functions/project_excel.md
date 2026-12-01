# project_excel

Berkas papan SDLC berisi project yang sedang tersaring di layar.

## Definition

- **Type:** Function
- **Namespace:** `agile.views`

```python
def project_excel(request)
```

## Remarks

**POST, bukan GET, dan itu bukan kerapian.** Export tidak cuma membaca: ia
menanam penanda pada tiap baris yang ikut di dalamnya, dan penanda itu yang
membuat berkasnya bisa dimasukkan kembali tanpa menggandakan isinya. Sebuah
GET yang menulis lolos begitu saja dari `AppAccessMiddleware`, yang menyaring
akses tulis per method dan membiarkan method aman lewat -- jadi pengguna
yang cuma boleh membaca akan bisa menulis penanda lewat tautan biasa. Ia juga
dijalankan oleh apa pun yang memuat tautan di muka.

Karena method-nya tidak aman, penjagaannya sudah selesai di middleware itu
dan tidak diulang di sini; alasan kenapa penyaringannya tinggal di satu
tempat ada di `custom_auth/middleware.py`.

Lingkupnya seluruh baris yang lolos filter, bukan halaman yang sedang
terbuka: yang diminta orang saat menekan tombolnya adalah daftar yang barusan
ia susun, bukan sepuluh baris pertamanya. Filternya sendiri dibaca dari query
string yang dibawa `action` form-nya, jadi berkas yang turun dan tabel yang
terbaca di layar tidak bisa berisi project yang berbeda.

Daftar pk-nya disebut apa adanya, bukan `None`. Filter yang tidak menyisakan
satu project pun harus menghasilkan berkas kosong, bukan berkas berisi
seluruh papan.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
