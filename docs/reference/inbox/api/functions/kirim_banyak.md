# kirim_banyak

`kirim` untuk sekumpulan user sekaligus, dengan satu serah-terima ke WhatsApp untuk semuanya.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def kirim_banyak(penerima, notice, url='', **values)
```

## Remarks

Yang None dilewati dan yang kembar dibuang: daftar penerima biasanya disusun
dari kolom tugas yang boleh kosong dan dari peran yang boleh dipegang orang
yang sama, dan satu orang tidak menerima kabar yang sama dua kali.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `penerima` | - | - |
| `notice` | - | - |
| `url` | - | `''` |
| `values` | - | `{}` |
