# status_menurut_ledger

Status campaign ini menurut uang yang benar-benar sudah bergerak.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Campaign`

```python
def status_menurut_ledger()
```

## Remarks

Satu tangga, dan arahnya cuma maju: terkumpul penuh, dana mulai cair,
lalu kewajiban ke investor habis. Ditulis sebagai satu fungsi dan bukan
sebagai `if` yang tersebar di `escrow.py` karena dua pemanggilnya harus
sependapat -- kabar kustodian yang membukukan setiap kejadian uang, dan
seed yang menyusun keadaan contoh sekaligus di akhir. Aturan yang
disalin ke pemanggil kedua adalah cara paling mudah demo memajang
campaign yang statusnya tidak mungkin terjadi di aplikasinya.

Yang **tidak** dikerjakan di sini: menyimpan. Fungsi ini menjawab, dan
yang memutuskan menyimpannya `escrow._majukan_campaign` -- supaya
pertanyaannya bisa ditanyakan template dan tes tanpa menulis apa pun.
