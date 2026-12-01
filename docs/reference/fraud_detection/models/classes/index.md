# Classes (fraud_detection.models)

| Class | Description |
| :--- | :--- |
| [Alert](Alert/index.md) | One match of one rule version, identified by what it matched (`fingerprint`). |
| [AlertEvent](AlertEvent/index.md) | Append-only trail of an alert: detection, then each reviewer decision. |
| [AlertQuerySet](AlertQuerySet/index.md) | QuerySet khusus `Alert` untuk menganotasi `status` terkini berdasarkan `AlertEvent` paling akhir. |
| [AlertRecord](AlertRecord/index.md) | One source row behind an alert, with the values the rule read from it then. |
| [ErpAccount](ErpAccount/index.md) | One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync. |
| [RuleRun](RuleRun/index.md) | One rule a scan ran to the end. A rule switched off or failing in a scan has none, so the risk score does not read its alerts as no longer matched when they were simply not checked. |
| [RuleSetting](RuleSetting/index.md) | What a reviewer set for one rule: on or off, and its numbers. A rule with no row runs on its defaults. |
| [ScanRun](ScanRun/index.md) | One run of every active rule: when, and how many matches and new alerts. |
| [SettingChange](SettingChange/index.md) | Append-only trail of every change to a rule's settings or to the sensitive accounts. |
| [Severity](Severity/index.md) | Kelas `TextChoices` tingkat keparahan risiko temuan Fraud (`HIGH`, `MEDIUM`, `LOW`). |
| [Status](Status/index.md) | The case states of the architecture doc §7.1, in the order a case moves. |
