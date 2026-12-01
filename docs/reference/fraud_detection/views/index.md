# fraud_detection.views

The alert queue, one alert with its evidence and trail, and each rule's settings.

## Definition

- **Type:** Module
- **Module:** Fraud Detection
- **Namespace:** `fraud_detection.views`

## Functions

| Function | Description |
| :--- | :--- |
| [account_mark](functions/account_mark.md) | Tick or untick one account as it is clicked, so nothing waits on a save button or a page change. |
| [accounts_sync](functions/accounts_sync.md) | View POST untuk menyinkronkan daftar akun dari ERP ke `ErpAccount` lalu kembali ke pengaturan aturan `ACCOUNT_RULE`. |
| [agent](functions/agent.md) | The Fraud Detection Agent's own cards, its Supervisor and its Manajer, one tab at a time. |
| [alert](functions/alert.md) | View untuk menampilkan halaman detail satu `Alert` beserta tabel bukti perbandingan, riwayat event, penjelasan risiko, dan form keputusan. |
| [alert_card](functions/alert_card.md) | View fragmen htmx yang merender ulang kartu antrean alert (`_alert_card.html`) beserta cakupan dan jumlahnya. |
| [alert_rows](functions/alert_rows.md) | View fragmen htmx yang merender ulang isi tabel antrean alert (`_alert_table.html`) saat paginasi atau filter berubah. |
| [alerts](functions/alerts.md) | View utama antrean temuan Fraud Detection yang merender kartu dan tabel alert berpaginasi. |
| [decide](functions/decide.md) | View POST untuk memvalidasi `DecisionForm`, mencatat keputusan pada `Alert`, memperbarui skor risiko, dan kembali ke detail alert. |
| [evaluation](functions/evaluation.md) | `{rule key: {closed, legitimate, share}}`: how reviewers closed each rule's alerts, the rule's own track record (doc §15, phase 3 "evaluasi"). `share` is the percent closed as legitimate, a false positive by the reviewer's word; None before anything is closed. |
| [manual](functions/manual.md) | The user manual, sent inline so the browser previews it. The top bar links here (`shell/_manual_link.html`). |
| [overview_page](functions/overview_page.md) | Where the findings stand: the figures, the review stages, the checks they come from, their age and outcome, the Supervisor's week, and who verified what. |
| [rule](functions/rule.md) | View untuk menampilkan halaman pengaturan satu aturan deteksi, riwayat perubahan, dan pemilih akun untuk `GL-MAN-007`. |
| [rule_states](functions/rule_states.md) | `{rule key: 'on' \| 'waiting' \| 'off'}`; GL-MAN-007 waits while no account is ticked. One answer for every screen. |
| [rule_update](functions/rule_update.md) | View POST untuk memvalidasi `RuleSettingsForm`, menyimpan perubahan `RuleSetting`, dan mencatat jejaknya di `SettingChange`. |
| [rules](functions/rules.md) | View halaman daftar seluruh aturan Fraud Detection beserta jumlah alert terbuka, status aktif, dan catatan evaluasinya. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACCOUNTS_PER_PAGE](attributes/ACCOUNTS_PER_PAGE.md) | Jumlah baris `ErpAccount` per halaman pada pemilih akun di pengaturan aturan `GL-MAN-007` (`50`). |
| [alert_table_spec](attributes/alert_table_spec.md) | Deklarasi `TableSpec` untuk tabel antrean alert lengkap dengan cakupan terbuka/semua, kolom, dan filternya. |
| [APP_SLUG](attributes/APP_SLUG.md) | Slug modul `'fraud_detection'` untuk memeriksa hak akses tulis pengguna pada aplikasi Fraud Detection. |
| [DATE_KEYS](attributes/DATE_KEYS.md) | Himpunan kunci kolom snapshot yang nilainya berformat tanggal ISO agar diformat sebagai tanggal pada tabel bukti. |
| [FIELDS](attributes/FIELDS.md) | Kamus pemetaan kunci kolom snapshot bukti ke pasangan `(judul kolom, teks penjelasan hover)`. |
| [HINTS_BY_TITLE](attributes/HINTS_BY_TITLE.md) | Kamus pemetaan judul kolom tabel bukti ke teks penjelasan hover yang diturunkan dari `FIELDS`. |
| [MANUAL](attributes/MANUAL.md) | Path berkas PDF panduan pengguna (`manual/user-manual.pdf`) di dalam direktori `fraud_detection`. |
| [MONEY_KEYS](attributes/MONEY_KEYS.md) | Tuple kunci kolom snapshot (`'amount'`, `'usual_amount'`, `'largest_before'`) yang ditampilkan bersama kode mata uangnya. |
| [QUEUE_ORDER](attributes/QUEUE_ORDER.md) | Tuple urutan antrean temuan berdasarkan `risk_score` tertinggi (null di akhir), `-detected_at`, dan `-pk`. |
| [SOURCE_KINDS](attributes/SOURCE_KINDS.md) | Kamus pemetaan nama sumber model AP ke parameter jenis sumber pada rute `account_payable:agent_source`. |
| [SOURCE_LABELS](attributes/SOURCE_LABELS.md) | Kamus pemetaan nama model atau tabel sumber bukti ke label ramah pembaca pada tabel bukti alert. |
| [VALUE_LABELS](attributes/VALUE_LABELS.md) | Kamus pemetaan kunci kolom snapshot bukti ke judul kolom tampilannya yang diturunkan dari `FIELDS`. |
