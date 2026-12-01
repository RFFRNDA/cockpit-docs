# bukti_yang_boleh_dibereskan

Dokumen `pk`, hanya kalau sudut pandang ini masih boleh membereskannya.

## Definition

- **Type:** Function
- **Namespace:** `shipfund.views`

```python
def bukti_yang_boleh_dibereskan(request, pk)
```

## Remarks

Dua penjaga, dan keduanya menolak alih-alih menyembunyikan tombolnya --
alasannya di kepala `access.py`. Yang pertama **izin**, dijawab`boleh_membereskan` di atas. Yang kedua **keadaan**: berkas yang sudah
diajukan ke surveyor berhenti jadi berkas kerja produksi dan jadi bahan
pemeriksaan orang lain, dan itu ditanyakan ke `Document.boleh_disunting` --
satu tempat yang dipakai template untuk memilih menampilkan tombolnya dan
dipakai di sini untuk menolak orang yang mengetik URL-nya langsung.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
