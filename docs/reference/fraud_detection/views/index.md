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
| [accounts_sync](functions/accounts_sync.md) | - |
| [agent](functions/agent.md) | The Fraud Detection Agent's own cards, its Supervisor and its Manajer, one tab at a time. |
| [alert](functions/alert.md) | - |
| [alert_card](functions/alert_card.md) | - |
| [alert_rows](functions/alert_rows.md) | - |
| [alerts](functions/alerts.md) | - |
| [decide](functions/decide.md) | - |
| [evaluation](functions/evaluation.md) | `{rule key: {closed, legitimate, share}}`: how reviewers closed each rule's alerts, the rule's own track record (doc §15, phase 3 "evaluasi"). `share` is the percent closed as legitimate, a false positive by the reviewer's word; None before anything is closed. |
| [manual](functions/manual.md) | The user manual, sent inline so the browser previews it. The top bar links here (`shell/_manual_link.html`). |
| [overview_page](functions/overview_page.md) | Where the findings stand: the figures, the review stages, the checks they come from, their age and outcome, the Supervisor's week, and who verified what. |
| [rule](functions/rule.md) | - |
| [rule_states](functions/rule_states.md) | `{rule key: 'on' \| 'waiting' \| 'off'}`; GL-MAN-007 waits while no account is ticked. One answer for every screen. |
| [rule_update](functions/rule_update.md) | - |
| [rules](functions/rules.md) | - |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACCOUNTS_PER_PAGE](attributes/ACCOUNTS_PER_PAGE.md) | - |
| [alert_table_spec](attributes/alert_table_spec.md) | - |
| [APP_SLUG](attributes/APP_SLUG.md) | - |
| [DATE_KEYS](attributes/DATE_KEYS.md) | - |
| [FIELDS](attributes/FIELDS.md) | - |
| [HINTS_BY_TITLE](attributes/HINTS_BY_TITLE.md) | - |
| [MANUAL](attributes/MANUAL.md) | - |
| [MONEY_KEYS](attributes/MONEY_KEYS.md) | - |
| [QUEUE_ORDER](attributes/QUEUE_ORDER.md) | - |
| [SOURCE_KINDS](attributes/SOURCE_KINDS.md) | - |
| [SOURCE_LABELS](attributes/SOURCE_LABELS.md) | - |
| [VALUE_LABELS](attributes/VALUE_LABELS.md) | - |
