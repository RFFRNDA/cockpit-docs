# media_monitoring.views

Menyediakan view dashboard Media Monitoring, pemicu pembuatan draft insight di agent_news, serta ekspor laporan ke format PDF, DOCX, dan XLSX.

## Definition

- **Type:** Module
- **Module:** Media Monitoring
- **Namespace:** `media_monitoring.views`

## Functions

| Function | Description |
| :--- | :--- |
| [ai_status](functions/ai_status.md) | What the viewer can do about cards that are not ready; None when every card is. |
| [dashboard](functions/dashboard.md) | Menampilkan halaman dashboard Media Monitoring beserta filter kanal, kata kunci, grafik seri, status AI, dan daftar berita negatif untuk tab berita. |
| [docx](functions/docx.md) | Menghasilkan dan mengunduh laporan Media Monitoring dalam format DOCX berdasarkan filter serta bagian yang dipilih sambil mencatat log unduhan. |
| [generate](functions/generate.md) | Ask agent_news to draft the cards of one tab for a custom range or keywords. |
| [negative_news](functions/negative_news.md) | {state, kind, items} from the `_news_params` read: state is 'ready', 'empty' or 'unavailable' (also when agent_news is not configured). The PDF passes None to keep each summary whole. |
| [pdf](functions/pdf.md) | Menghasilkan dan mengunduh laporan Media Monitoring dalam format PDF berdasarkan filter serta bagian yang dipilih sambil mencatat log unduhan. |
| [xlsx](functions/xlsx.md) | Menghasilkan dan mengunduh rekap laporan Media Monitoring dalam format XLSX untuk seluruh slot dan seri sambil mencatat log unduhan. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [APP](attributes/APP.md) | Nama aplikasi untuk dekorator pemeriksaan hak akses pada view Media Monitoring. |
| [DOCX_TYPE](attributes/DOCX_TYPE.md) | Tipe MIME standar untuk respons unduhan dokumen Word (.docx). |
| [logger](attributes/logger.md) | Logger modul untuk mencatat aktivitas dan penolakan antrean pembuatan insight Media Monitoring. |
| [NEWS_POOL](attributes/NEWS_POOL.md) | Jumlah maksimum artikel negatif yang diambil dari API untuk pemeringkatan jangkauan sebelum disaring menjadi daftar berita negatif teratas. |
| [SUMMARY_CHARS](attributes/SUMMARY_CHARS.md) | Batas panjang karakter ringkasan artikel berita negatif pada tampilan web sebelum dipotong dengan elipsis. |
