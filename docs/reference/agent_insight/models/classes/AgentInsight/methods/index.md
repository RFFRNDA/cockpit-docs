# Methods (AgentInsight)

| Method | Description |
| :--- | :--- |
| [as_of](as_of.md) | The row one agent wrote at `moment`, as another agent quotes it (target None: any target); None when no row was written then, an older one being another reading. A minute's slack each side: the two sides write the same moment with their own precision. |
| [riwayat](riwayat.md) | Insight sebelumnya untuk target yang sama, terbaru dulu. |
| [terbaru](terbaru.md) | One agent's latest row for `target` (None: any target, as `as_of`), written at or before `before` when given: the highest cursor, for the reason `terbaru_per_target` gives. None before the first one. |
| [terbaru_per_target](terbaru_per_target.md) | Keadaan sekarang: satu baris terbaru per (app_label, target). |
