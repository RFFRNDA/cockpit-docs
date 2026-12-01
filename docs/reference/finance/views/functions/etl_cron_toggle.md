# etl_cron_toggle

Nyalakan atau matikan sinkronisasi terjadwal.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def etl_cron_toggle(request)
```

## Remarks

Yang berpindah satu berkas penanda di folder run, dan itu saja. Crontab
mesinnya tidak pernah dibaca maupun ditulis dari sini -- alasan lengkapnya
di `ship_monitor/cron_switch`. Yang membaca penanda itu wrapper yang
dijalankan cron tiap pagi, jadi saklarnya berlaku pada run terjadwal
berikutnya, bukan pada yang sedang berjalan.

Haknya sama dengan tombol Sync: yang mematikan sinkronisasi harian
memutuskan untuk semua orang yang membaca angkanya besok pagi. Diperiksa
lagi di sini walau tombolnya memang cuma dirender untuk admin, karena
POST-nya bisa dikirim tanpa lewat halaman ini.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
