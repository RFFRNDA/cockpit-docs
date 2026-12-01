# Functions (fraud_detection.views)

| Function | Description |
| :--- | :--- |
| [account_mark](account_mark.md) | Tick or untick one account as it is clicked, so nothing waits on a save button or a page change. |
| [accounts_sync](accounts_sync.md) | View POST untuk menyinkronkan daftar akun dari ERP ke `ErpAccount` lalu kembali ke pengaturan aturan `ACCOUNT_RULE`. |
| [agent](agent.md) | The Fraud Detection Agent's own cards, its Supervisor and its Manajer, one tab at a time. |
| [alert](alert.md) | View untuk menampilkan halaman detail satu `Alert` beserta tabel bukti perbandingan, riwayat event, penjelasan risiko, dan form keputusan. |
| [alert_card](alert_card.md) | View fragmen htmx yang merender ulang kartu antrean alert (`_alert_card.html`) beserta cakupan dan jumlahnya. |
| [alert_rows](alert_rows.md) | View fragmen htmx yang merender ulang isi tabel antrean alert (`_alert_table.html`) saat paginasi atau filter berubah. |
| [alerts](alerts.md) | View utama antrean temuan Fraud Detection yang merender kartu dan tabel alert berpaginasi. |
| [decide](decide.md) | View POST untuk memvalidasi `DecisionForm`, mencatat keputusan pada `Alert`, memperbarui skor risiko, dan kembali ke detail alert. |
| [evaluation](evaluation.md) | `{rule key: {closed, legitimate, share}}`: how reviewers closed each rule's alerts, the rule's own track record (doc §15, phase 3 "evaluasi"). `share` is the percent closed as legitimate, a false positive by the reviewer's word; None before anything is closed. |
| [manual](manual.md) | The user manual, sent inline so the browser previews it. The top bar links here (`shell/_manual_link.html`). |
| [overview_page](overview_page.md) | Where the findings stand: the figures, the review stages, the checks they come from, their age and outcome, the Supervisor's week, and who verified what. |
| [rule](rule.md) | View untuk menampilkan halaman pengaturan satu aturan deteksi, riwayat perubahan, dan pemilih akun untuk `GL-MAN-007`. |
| [rule_states](rule_states.md) | `{rule key: 'on' \| 'waiting' \| 'off'}`; GL-MAN-007 waits while no account is ticked. One answer for every screen. |
| [rule_update](rule_update.md) | View POST untuk memvalidasi `RuleSettingsForm`, menyimpan perubahan `RuleSetting`, dan mencatat jejaknya di `SettingChange`. |
| [rules](rules.md) | View halaman daftar seluruh aturan Fraud Detection beserta jumlah alert terbuka, status aktif, dan catatan evaluasinya. |
