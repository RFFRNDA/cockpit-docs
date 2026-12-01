# etl_cashflow_history

Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def etl_cashflow_history(request)
```

## Remarks

Sumbernya `SnapshotStore`, bukan `RunStore`: yang terakhir cuma mengenal
run yang dipicu tombol di halaman ini, sedangkan snapshot ditulis dari
dalam command itu sendiri terlepas dari siapa yang memicunya -- jadi run
cron tiap pagi ikut tercatat di sini tanpa halaman perlu tahu wrapper
cron itu ada. Itu juga yang menjawab pertanyaan "sync-nya menghasilkan
apa" yang tidak dijawab status run/cron saja: status cuma bilang
selesai/gagal, bukan apakah ada baris yang benar-benar bergerak.

Admin only, alasan yang sama dengan panel Sync: yang ditarik toh berakhir
di halaman yang sama, tapi ini tetap rincian operasional yang bukan untuk
semua orang.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
