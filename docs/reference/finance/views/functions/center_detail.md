# center_detail

Satu center dilihat dari kedua sisinya sekaligus.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_detail(request, pk)
```

## Remarks

Menggantikan halaman detail revenue center, yang cuma bisa menjawab separuh
pertanyaannya: ia menyaring `revenue_centre` saja, jadi "dipakai di mana saja
aku" terjawab sementara "pakai dana dari mana saja aku" tidak punya tempat
sama sekali. Keduanya sifat satu center yang sama, jadi yang benar satu
halaman dengan dua tabel, bukan dua halaman dengan satu tabel masing-masing.

Kedua tabel dibangun di sini seluruhnya, tidak menyusul lewat htmx seperti
matriks: yang dihitung di muka cuma dua `COUNT(*)` per tabel plus enam
agregat kartu, bukan perkalian baris x kolom yang jumlahnya mengikuti data.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
