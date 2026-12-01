# download_cash_schedule_excel

Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def download_cash_schedule_excel(request)
```

## Remarks

Dua tombol memakai view yang sama dan cuma querystringnya yang membedakan.
"Download Excel" di header halaman mengirim URL polos dan mendapat seluruh
entri; "Download Filtered" di panel chart mengirim rentang tanggal beserta
keempat set filter tabel, sehingga berkasnya sama isinya dengan yang terbaca
di layar saat tombolnya diklik.

``?page=N&size=S`` memotongnya jadi berkas ke-N dari ``S`` baris (`_export_size`).
URL tanpa ``page`` tetap mengirim seluruhnya; yang memakai potongan itu menu di
tombol Download All, yang tahu ada berapa halaman karena halamannya sudah
menghitung. Berkasnya ditulis sambil dibuat, dan satu mesin hanya menyusun
beberapa berkas sekaligus (`excel_budget.slot`): yang kehabisan tempat dijawab 503.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
