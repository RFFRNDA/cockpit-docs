# DocumentDeleteView

Menghapus satu bukti yang belum sampai ke surveyor, berikut berkasnya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class DocumentDeleteView
```

## Remarks

Berkasnya ikut dihapus dari storage, bukan cuma barisnya: baris yang hilang
sementara berkasnya tetap terbuka di media/ membuat "dihapus" di layar
berbeda dengan "dihapus" di server, dan yang dipercaya penggunanya yang di
layar.

## Methods

| Method | Description |
| :--- | :--- |
| [post](methods/post.md) | Memeriksa hak pengelolaan melalui bukti_yang_boleh_dibereskan, menghapus baris Document serta berkas fisiknya dari storage, lalu mengarahkan ke halaman progres atau next. |
