# Methods (CampaignFormView)

| Method | Description |
| :--- | :--- |
| [boleh_status](boleh_status.md) | Status campaign-nya boleh dipilih sendiri di form ini? |
| [get](get.md) | Memeriksa hak sunting melalui _refuse_if_closed lalu merender PaketCampaignForm untuk membuat atau menyunting campaign. |
| [objek](objek.md) | Campaign yang sedang disunting, atau `None` untuk yang baru. |
| [post](post.md) | Memvalidasi hak sunting dan PaketCampaignForm, menetapkan owner saat pembuatan baru, menyimpan campaign beserta skema dan rekening escrow secara atomik, lalu mengarahkan ke halaman detail. |
| [render](render.md) | Mengembalikan TemplateResponse berisi PaketCampaignForm, objek campaign bila sudah ada, flag boleh_ajukan, dan profil investor aktif. |
