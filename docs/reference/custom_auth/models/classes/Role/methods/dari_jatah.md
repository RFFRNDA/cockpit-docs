# dari_jatah

Buat role beserta baris izinnya dari satu entri jatah modul.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def dari_jatah(code, jatah, building=())
```

## Remarks

Bentuk dict itu diterjemahkan jadi baris lewat `_write_entry` (juga
dipakai `apply_entry` untuk `ensure_roles --sync`). Yang memanggil`dari_jatah` adalah `ensure_roles` dan setter `CustomUser.role`, dan
keduanya harus menghasilkan role yang persis sama supaya role yang lahir
di tes tidak berbeda dari yang lahir saat deploy.
`building` is the codes being made above this one, so a setting whose
parents lead back to a role in it fails instead of recursing without end.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `code` | - | - |
| `jatah` | - | - |
| `building` | - | `()` |
