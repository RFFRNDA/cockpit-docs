# LandingView

Halaman depan, yang untuk pengunjung tanpa sesi adalah halaman login.

## Definition

- **Type:** Class
- **Namespace:** `ship_monitor.views`
- **Bases:** `TemplateView`

```python
class LandingView
```

## Remarks

Form username/password dan tombol IM4 SSO ada di sini, bukan di `/admin/`,
dan `settings.LOGIN_URL` menunjuk ke sini. Karena itu view ini yang harus
tahu cara memulangkan orang ke halaman yang tadi dibukanya: yang
mengirimnya ke sini `AppAccessMiddleware` atau `serve_media`, dan keduanya
sudah menuliskan halaman itu di parameter `next`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [canvas](attributes/canvas.md) | - |
| [template_name](attributes/template_name.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | - |
| [get_context_data](methods/get_context_data.md) | - |
| [post](methods/post.md) | - |
| [tujuan_setelah_login](methods/tujuan_setelah_login.md) | `tujuan` kalau ia masih halaman di host ini, kalau tidak halaman depan. |
