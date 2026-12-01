# fraud_detection.models

Fraud indicators found by rules, and what reviewers decided about each.

## Definition

- **Type:** Module
- **Module:** Fraud Detection
- **Namespace:** `fraud_detection.models`

## Remarks

An alert is an indicator to check, never a verdict: the reviewer's decision is
what closes it (architecture doc §7). Nothing here points at another app by
foreign key. A source row is named by its model label and id, as the doc's`source_record_id` does, so this module can be removed without a migration in
the apps it reads, and an alert outlives the row it was raised on.

## Classes

| Class | Description |
| :--- | :--- |
| [Alert](classes/Alert/index.md) | One match of one rule version, identified by what it matched (`fingerprint`). |
| [AlertEvent](classes/AlertEvent/index.md) | Append-only trail of an alert: detection, then each reviewer decision. |
| [AlertQuerySet](classes/AlertQuerySet/index.md) | QuerySet khusus `Alert` untuk menganotasi `status` terkini berdasarkan `AlertEvent` paling akhir. |
| [AlertRecord](classes/AlertRecord/index.md) | One source row behind an alert, with the values the rule read from it then. |
| [ErpAccount](classes/ErpAccount/index.md) | One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync. |
| [RuleRun](classes/RuleRun/index.md) | One rule a scan ran to the end. A rule switched off or failing in a scan has none, so the risk score does not read its alerts as no longer matched when they were simply not checked. |
| [RuleSetting](classes/RuleSetting/index.md) | What a reviewer set for one rule: on or off, and its numbers. A rule with no row runs on its defaults. |
| [ScanRun](classes/ScanRun/index.md) | One run of every active rule: when, and how many matches and new alerts. |
| [SettingChange](classes/SettingChange/index.md) | Append-only trail of every change to a rule's settings or to the sensitive accounts. |
| [Severity](classes/Severity/index.md) | Kelas `TextChoices` tingkat keparahan risiko temuan Fraud (`HIGH`, `MEDIUM`, `LOW`). |
| [Status](classes/Status/index.md) | The case states of the architecture doc §7.1, in the order a case moves. |

## Functions

| Function | Description |
| :--- | :--- |
| [latest_scan](functions/latest_scan.md) | Mengembalikan objek `ScanRun` terbaru yang telah memiliki waktu selesai (`finished_at__isnull=False`), atau `None`. |
| [record](functions/record.md) | Upsert one rule finding; returns True when it raised a new alert. |
| [subject](functions/subject.md) | Who a finding is about, from its first evidence row: the vendor, else the account, else the document. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACCOUNT_GROUPS](attributes/ACCOUNT_GROUPS.md) | Kamus pemetaan kode `internal_group` akun ERP (`asset`, `liability`, `equity`, `income`, `expense`, `off_balance`) ke label bahasa Indonesia. |
| [DECISIONS](attributes/DECISIONS.md) | Tuple nilai `Status` yang ditawarkan kepada peninjau saat memutuskan suatu alert. |
| [OPEN_STATUSES](attributes/OPEN_STATUSES.md) | Tuple nilai `Status` untuk kasus alert yang masih terbuka dan memerlukan tindakan peninjau. |
