# app_choices

Nama app yang bisa disebut sebuah baris izin.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def app_choices()
```

## Remarks

Diturunkan dari jatah role, bukan diketik ulang sebagai daftar kedua: app
yang ditambahkan ke sebuah role ikut bisa diberikan per user tanpa ada yang
perlu ingat menyalinnya ke sini. Yang ikut: `'*'`, baris yang membuka
semuanya, supaya ia bisa disebut baris izin seperti nama lainnya.

Scopes registered by their owning app (`custom_auth.scopes`) join the
list, labelled with the tab name they stand for. Sorting puts each one
right under its module.

These are keys, one row of the Access Control matrix each. A stored row
holds a key as two columns, whose choices are `module_choices` and`scope_choices`; migrations before 0014 name this function as the choices
of `app`, so it stays importable under this name.
