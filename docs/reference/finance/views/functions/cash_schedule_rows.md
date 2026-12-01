# cash_schedule_rows

Satu halaman baris untuk satu dari keempat tabel cash schedule.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_schedule_rows(request)
```

## Remarks

Halaman ini menggambar sepuluh baris sekaligus. Sebelumnya kesepuluhnya
dipilih di browser dari seluruh entri window yang sudah diunduh, jadi yang
dibayar tiap kunjungan besar data dan bukan besar yang tergambar -- dan pada
rentang "seluruh entri tercatat" itu berarti belasan MB JSON untuk sepuluh
baris yang terlihat.

Karena barisnya dipotong di server, penyaringnya ikut pindah ke sini: kotak
cari, Category, dan Status yang cuma menyaring halaman yang sedang termuat
adalah filter yang berbohong. Yang membacanya modul yang sama dengan tombol
Download Filtered (``cash_schedule_filters``), jadi berkas unduhan dan tabel
di layar mustahil menyaring dengan aturan berbeda.

``table`` menyebut kuadrannya (``pi``/``po``/``ai``/``ao``) dan diuji
terhadap daftar yang sah, bukan dipakai apa adanya: ia menentukan entri mana
yang dibaca.

Daftar isi kedua dropdown ikut dikirim hanya di halaman pertama. Ia tidak
berubah selama window-nya sama, dan menghitungnya ulang tiap tombol
halaman ditekan berarti dua query tambahan untuk jawaban yang itu-itu juga.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
