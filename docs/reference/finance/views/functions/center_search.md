# center_search

Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_search(request)
```

## Remarks

Bentuk balikannya kontrak ``data-combobox-src`` di
``static/js/shared/combobox.js``: ``results`` berisi ``{id, label}``, dan
``truncated`` memberi tahu panelnya bahwa masih ada yang tidak muat sehingga
ia bisa meminta kata kuncinya dipersempit.

**Satu endpoint untuk kedua field center di form entri manual.** Dulu dua,
satu per sisi, karena keduanya menawarkan baris dari tabel yang berbeda;
sekarang keduanya memilih dari daftar center yang sama, dan yang membedakan
perannya di entri yang sedang diisi -- bukan daftar yang ditawarkan.

Yang dicari persis kedua bagian label yang ditawarkan panelnya -- ``str()``
center merangkai `display_code` dan `display_name`, dan kolom hasil`with_display_columns` adalah kembaran SQL keduanya. Menyaring field
mentahnya membuat panel ini tidak menemukan label yang ia tulis sendiri:
nama proyek center hasil ETL tinggal di ``description``, sementara ``name``
cuma memuat kodenya.

``icontains``, bukan ``startswith``: yang dicari orang biasanya potongan kode
di tengah, dan justru ketidakmampuan itulah yang membuat type-ahead bawaan
``<select>`` tidak menolong pada tabel center sebesar ini.

Tidak disaring ke center yang punya entri kas seperti halaman daftar center.
Mencatat entri untuk center yang belum pernah dipakai justru cara center itu
mulai terpakai, jadi menyembunyikannya di sini menutup satu-satunya jalan
keluar dari keadaan itu.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
