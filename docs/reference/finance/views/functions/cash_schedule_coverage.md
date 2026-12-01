# cash_schedule_coverage

Berapa entri yang tercatat seluruhnya, terlepas dari window yang dibuka.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_schedule_coverage(request)
```

## Remarks

Halaman cuma menggambar entri di dalam rentang tanggalnya, dan itu memang
benar -- tapi window yang terisi *sebagian* terbaca persis sama dengan data
yang isinya memang cuma segitu. Kedua ujungnya sudah punya suara: tidak ada
entri sama sekali diganti panel ajakan import, dan tabel yang kosong di
dalam window menyebut window-nya lalu menunjuk kontrol rentang. Yang di
tengah -- 27 baris tergambar dari 470 yang tercatat -- tidak punya suara
sampai angka ini ada.

Dipisah dari render halamannya dengan alasan yang sama seperti`cash_schedule_download_pages`: COUNT(*) di sini tidak ikut dibatasi window
seperti query lain di halaman ini, jadi ia diambil sesudah halamannya
terlihat alih-alih jadi ongkos yang dibayar setiap kunjungan.

Dipecah actual/planned karena keduanya duduk di tab yang berbeda; satu
angka gabungan tidak menjawab tab yang sedang dilihat.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
