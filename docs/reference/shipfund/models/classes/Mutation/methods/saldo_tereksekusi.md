# saldo_tereksekusi

Saldo rekening ini menurut baris yang sudah dieksekusi kustodian.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Mutation`

```python
def saldo_tereksekusi(rekening)
```

## Remarks

Baris DIINSTRUKSIKAN sengaja tidak ikut: uangnya masih ada di rekening
sampai kustodian benar-benar memindahkannya, dan mengurangkannya lebih
awal membuat halaman menampilkan saldo yang tidak dimiliki siapa pun.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rekening` | - | - |
