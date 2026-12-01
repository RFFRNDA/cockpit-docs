# matrix_axis_centers

Center yang pernah dipakai di satu sisi, urut kode -- satu sumbu matriks.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def matrix_axis_centers(side, include_ids=())
```

## Remarks

Sebelum `CostCenter` dan `RevenueCenter` dilipat ke `CenterData`, ini
seluruh isi tabel sisinya -- dan tabel itu **bukan** salinan seluruh center:`CashFlowLoader._resolve_centers` cuma membuat baris di sisi yang
benar-benar dilihatnya, jadi 'Pengembalian PMN2021' punya baris cost tanpa
punya baris revenue. Keanggotaan tabel itulah yang menjawab "pernah jadi
sumber dana atau tidak".

Satu tabel berarti pertanyaan itu tidak lagi bisa dijawab keanggotaan, dan
yang menggantikannya `Exists` ke kolom entri sisi itu -- satu index lookup
per center yang berhenti di baris pertama. Beda satu-satunya dari perilaku
lama: center yang barisnya pernah dibuat tapi entrinya sudah pindah tidak
lagi menempati sumbu sebagai kolom yang seluruh selnya kosong.

``include_ids`` ikut tampil walau gagal tes itu, dan itu aturan yang sama
dengan chip di panel filter (02 §3): pilihan yang sedang terpasang tidak
pernah hilang dari layar. Filter terakhir dipulihkan dari session dan URL
lama masih beredar, jadi center yang entrinya sudah pindah tetap harus punya
barisnya -- kalau tidak, pilihannya menyaring tanpa satu pun penanda.

Dua pemanggil di luar halaman -- `export_matrix_excel` dan`compare_matrix_pivot` -- membaca sumbu yang sama persis dengan halamannya:
berkas unduhan yang barisnya berbeda dari tabel tempat tombolnya diklik
bukan export, melainkan laporan kedua.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `side` | - | - |
| `include_ids` | - | `()` |
