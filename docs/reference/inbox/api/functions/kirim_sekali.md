# kirim_sekali

`kirim`, tapi tidak mengulang selama `penerima` masih punya kabar `notice` belum dibaca untuk `url` yang sama.

## Definition

- **Type:** Function
- **Namespace:** `inbox.api`

```python
def kirim_sekali(penerima, notice, url='', **values)
```

## Remarks

Untuk kejadian yang bisa terpicu berkali-kali sebelum orangnya sempat membuka
kotak masuk (satu sinkronisasi mengubah belasan baris yang sama-sama
menggugurkan jawabannya): salinan kedua tidak menambah informasi di atas yang
pertama, juga tidak di WhatsApp. Mengembalikan baris yang dibuat, atau None bila tidak membuat.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `penerima` | - | - |
| `notice` | - | - |
| `url` | - | `''` |
| `values` | - | `{}` |
