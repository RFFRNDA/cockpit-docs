# Attributes (Entry)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | `str \| None` | Kode vendor ERP (`receiver_id`) yang menyertai baris masukan, jika ada. |
| [is_vendor](is_vendor.md) | `bool \| None` | Penanda boolean opsional untuk menimpa aturan deteksi nama PT/CV bila status vendor sudah diketahui pemanggil. |
| [name](name.md) | `str \| None` | Nama vendor atau pihak penerima dari ERP maupun file impor. |
| [partner_id](partner_id.md) | `int \| None` | ID `res_partner` di ERP bila data berasal dari sync ERP. |
| [tax_number](tax_number.md) | `str \| None` | Nilai NPWP mentah milik partner ERP yang dibawa ke pencocokan vendor. |
