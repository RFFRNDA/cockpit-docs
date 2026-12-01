# bahan_banding_download

Workbook bahan banding yang sudah jadi, sebagai unduhan.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def bahan_banding_download(request, stamp)
```

## Remarks

Nama berkasnya diperiksa `BandingStore.resolve`, yang menolak apa pun yang
bentuknya bukan cap waktu **sebelum** menyentuhkannya ke filesystem. Nama
itu datang dari URL, jadi ia dikendalikan siapa pun yang bisa mengetik
alamat.

Haknya sama dengan yang menjalankan, bukan lebih longgar. Isi berkas ini
baris pembayaran ERP apa adanya -- lebih rinci daripada yang tampil di
halaman mana pun -- jadi ia tidak boleh jatuh ke pembaca yang cuma boleh
melihat laporan jadinya.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `stamp` | - | - |
