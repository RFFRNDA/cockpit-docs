# executive.views

The executive agents' page, read top to bottom as a problem climbs: what waits on the Director Agent, what the General Manager Agent chases, what each division Manajer reported to it, and the Corporate Secretary to ask.

## Definition

- **Type:** Module
- **Module:** Executive
- **Namespace:** `executive.views`

## Remarks

Both agents run in agent-monitoring once a morning (its app `cockpit_executive`), and their readings are pulled like
every agent's (`agent_insight.handoff`): one row a day each, under `AgentInsight.TARGET_ALL`. Verdicts, ranking
(nearest impact date first) and options are the agents'. Here they are only counted (the tiles) and dated against
today. Each row is linked and read now by the module that found it (`agent_insight.escalations.rows_linked`), so it
says what that module's card says of it, and a link the reader would be refused at is greyed with the reason.

Each row is listed once, at the highest level it reached: a row forwarded to the Director is not listed again under
the General Manager. The Director's risks are not listed: agent-monitoring builds them (`director.py` `risks`) from the
General Manager's nearest rows and its poor Manajers, which the page lists already, nearest first and worst first.
A row has one drawer (design 20 section 4), addressed by its identity, and every Manajer has one; each holds the whole
row and the agent readings it comes from. The checker's objections are left out, as on the Manajer cards
(`pinishi.agent_cards.ManagerDivision.manager_card`).

## Functions

| Function | Description |
| :--- | :--- |
| [board](functions/board.md) | The two readings and the Corporate Secretary's card, each left out while the lead hides it from everyone. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [AVATAR](attributes/AVATAR.md) | Pemetaan path gambar avatar untuk Director Agent dan General Manager Agent pada halaman Executive. |
| [BOD](attributes/BOD.md) | Label jenis baris untuk permintaan keputusan BoD yang diambil dari JENIS_LABEL. |
| [KIND_ICON](attributes/KIND_ICON.md) | Pemetaan jenis baris eskalasi ke nama ikon tampilan pada halaman Executive. |
| [ROLES](attributes/ROLES.md) | Deskripsi peran satu baris untuk Director Agent dan General Manager Agent yang ditampilkan di bawah nama masing-masing. |
| [STALE](attributes/STALE.md) | Teks label peringatan apabila laporan terakhir Manajer melebihi batas STALE_DAYS hari. |
| [STALE_DAYS](attributes/STALE_DAYS.md) | Batas jumlah hari maksimal sebelum laporan terakhir Manajer ditandai kedaluwarsa. |
| [UNDATED](attributes/UNDATED.md) | Teks fallback yang ditampilkan ketika baris masalah tidak memiliki impact_date. |
| [WORST_FIRST](attributes/WORST_FIRST.md) | Pemetaan urutan prioritas status kesehatan laporan Manajer dari yang terburuk lebih dulu. |
