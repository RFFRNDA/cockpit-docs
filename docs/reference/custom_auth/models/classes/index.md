# Classes (custom_auth.models)

| Class | Description |
| :--- | :--- |
| [CustomUser](CustomUser/index.md) | Model pengguna kustom turunan AbstractUser yang menyimpan relasi roles, atribut organisasi/kontak, serta logika resolusi izin RBAC dan status admin. |
| [CustomUserManager](CustomUserManager/index.md) | Manager that gives a new account the roles it names, and nothing it does not. |
| [PermissionGrant](PermissionGrant/index.md) | Satu baris = satu pemberian atau pencabutan akses untuk satu orang. |
| [PermissionGrantQuerySet](PermissionGrantQuerySet/index.md) | QuerySet kustom untuk PermissionGrant yang menyediakan filter grant aktif (live) serta sinkronisasi ulang flag admin saat penghapusan massal. |
| [PermissionLine](PermissionLine/index.md) | Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup. |
| [Position](Position/index.md) | A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury". |
| [Role](Role/index.md) | Peran yang dipegang seseorang, beserta jatah modulnya. |
| [RolePermission](RolePermission/index.md) | Satu baris kebijakan milik sebuah role. |
| [Salutation](Salutation/index.md) | Pilihan gelar sapaan (TextChoices) pada CustomUser.salutation yang terdiri atas Mr dan Ms. |
| [UsernameWord](UsernameWord/index.md) | A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`). |
