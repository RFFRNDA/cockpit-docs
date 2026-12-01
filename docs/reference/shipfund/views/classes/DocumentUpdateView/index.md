# DocumentUpdateView

Membetulkan satu bukti yang belum sampai ke surveyor: judulnya, berkasnya.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.views`
- **Bases:** `View`

```python
class DocumentUpdateView
```

## Remarks

Halaman tersendiri, bukan modal di halaman progres, karena isian berkas yang
sudah terisi punya keadaan yang harus terlihat: mengganti berkas dan
membiarkan berkas lama adalah dua hal berbeda, dan bedanya cuma terbaca
kalau nama berkas yang sekarang tertulis di sebelah isiannya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [template_name](attributes/template_name.md) | Path template HTML 'shipfund/document_form.html' untuk halaman penyuntingan dokumen bukti. |

## Methods

| Method | Description |
| :--- | :--- |
| [get](methods/get.md) | Memeriksa izin dan status lewat bukti_yang_boleh_dibereskan lalu merender DocumentForm untuk menyunting dokumen. |
| [post](methods/post.md) | Memvalidasi DocumentForm atas dokumen yang diizinkan bukti_yang_boleh_dibereskan, menyimpan pembaruan, menghapus berkas lama bila diganti, lalu mengarahkan ke halaman progres. |
| [render](methods/render.md) | Mengembalikan TemplateResponse berisi objek dokumen, milestone, campaign, dan DocumentForm. |
