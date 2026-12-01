# can

Boleh melakukan `action` di app ini?

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def can(app_name, action=ACTION_VIEW)
```

## Remarks

Tiga lapisan, dari yang paling khusus ke yang paling umum. Lapisan
yang punya jawaban menghentikan pencarian; lapisan yang diam meneruskan
pertanyaannya ke bawah:

PermissionGrant milik user ini
      -> RolePermission milik semua role yang dipegangnya,
         masing-masing bersama role induknya

Diam artinya "tidak menyebut app ini", bukan "menolak". Itu yang
membuat sebuah varian bisa mencabut satu modul dari induknya tanpa
ikut mewarisi ulang seluruh sisanya.

Di dalam satu lapisan, **`deny` menang atas `allow`**. Itu bukan
selera: pencabutan akses yang bisa dikalahkan pemberian yang datang
belakangan bukan pencabutan sama sekali. Yang lebih sempit juga menang
atas yang lebih luas -- `deny view` menutup sekalian `edit`, sedangkan`deny edit` menyisakan halamannya tetap terbaca. Antar role tidak ada
urutan: satu Deny di salah satunya menutup, selain itu satu Allow membuka.
`app_name` may be a scope ('pinishi.issues'). Each key is asked
through all layers before the next, broader one is: the scope, its
module, then the wildcard. So a row on the scope beats a per-user
grant on the whole module, and a deny on a module narrows a role that
holds the wildcard.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |
| `action` | - | `ACTION_VIEW` |
