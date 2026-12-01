# wbs_temuan_excel

Daftar anomali WBS satu proyek sebagai workbook, untuk diserahkan.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def wbs_temuan_excel(request, project_id)
```

## Remarks

Berkas, bukan halaman: yang menerimanya orang produksi yang memegang WBS-nya
dan yang memberi wewenang memo Finance, dan keduanya bekerja di luar
aplikasi ini. Kolomnya memuat kode dan nama apa adanya supaya barisnya bisa
dicari langsung di ERP.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `project_id` | - | - |
