# RegisterView

Pendaftaran investor.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class RegisterView
```

## Remarks

Open to visitors without an account, who get one. A signed-in account gets
an investor profile attached instead of a second account.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACCOUNT_CREATED](attributes/ACCOUNT_CREATED.md) | Pesan sukses terjemahan saat akun baru beserta profil investor berhasil dibuat bagi pengunjung belum login. |
| [PROFILE_ADDED](attributes/PROFILE_ADDED.md) | Pesan sukses terjemahan saat profil investor baru berhasil ditambahkan ke akun yang sudah login. |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/register.html' untuk halaman pendaftaran investor. |

## Methods

| Method | Description |
| :--- | :--- |
| [dispatch](methods/dispatch.md) | Memeriksa akun yang sedang login dan mengarahkan ke halaman portofolio apabila akun sudah memiliki profil Investor. |
| [get](methods/get.md) | Merender formulir pendaftaran RegistrasiInvestorForm sesuai status akun yang sedang login. |
| [post](methods/post.md) | Memvalidasi RegistrasiInvestorForm, menyimpan akun dan/atau profil investor, mengirim notifikasi pendaftaran, lalu mengarahkan ke katalog campaign. |
| [render](methods/render.md) | Mengembalikan TemplateResponse berisi objek form pendaftaran investor. |
