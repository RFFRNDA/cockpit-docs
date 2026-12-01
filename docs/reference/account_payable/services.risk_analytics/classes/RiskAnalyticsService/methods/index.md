# Methods (RiskAnalyticsService)

| Method | Description |
| :--- | :--- |
| [assess](assess.md) | `Risk` of one AP with an amount; None without one. |
| [assess_all](assess_all.md) | `Risk` of every AP of `entries` (default: every AP with an amount), highest score first. |
| [entries](entries.md) | The APs that can be scored (those with an amount), loaded with what `assess` reads. |
| [is_bank_vendor](is_bank_vendor.md) | Memeriksa apakah nama vendor tergolong bank berdasarkan kata `BANK`/`BANKS` atau daftar singkatan bank tertentu. |
| [level_counts](level_counts.md) | `{level: APs}` of `risks`, every level present. |
