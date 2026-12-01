# columns

Kolom tabelnya untuk permintaan ini.

## Definition

- **Type:** Method
- **Namespace:** `agile.views`
- **Class:** `GenericList`

```python
def columns(*, may_write)
```

## Remarks

Kolom `extra` milik tiap model, dan kolom aksi cuma digambar untuk yang
boleh mengubah data; keduanya dibaca juga oleh partial barisnya.
Kepala kolom, `colspan` keadaan kosong, dan panel filternya semuanya
dibaca dari daftar ini, jadi kolom yang gugur gugur di ketiganya
sekaligus -- termasuk `colspan`, yang tanpa lapisan ini adalah angka
mati yang diam saja saat salah.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `may_write` | - | - |
