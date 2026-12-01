# daftar_staff_dengan_filter

Daftar staff dengan search, filter, dan halaman yang sedang terpasang.

## Definition

- **Type:** Function
- **Namespace:** `hcm_system.views`

```python
def daftar_staff_dengan_filter(request)
```

## Remarks

Daftarnya berhalaman sepuluh baris dan disaring lewat query string.
Dipulangkan ke daftar polos, penilai yang sedang menyisir satu divisi
harus menyusun ulang filternya sebelum bisa menilai staff berikutnya --
md_files/design/13-tujuan-sesudah-simpan.md.

Query string-nya boleh datang dari request: yang menentukan tujuan sudah
selesai ditentukan sebelum `?`, dan basis URL-nya dirakit `reverse()`.
Alasan lengkapnya di docstring `url_halaman_ini()`,
ship_monitor/redirects.py.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
