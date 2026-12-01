# fraud_detection

## `fraud_detection.models`

Fraud indicators found by rules, and what reviewers decided about each.

An alert is an indicator to check, never a verdict: the reviewer's decision is
what closes it (architecture doc §7). Nothing here points at another app by
foreign key. A source row is named by its model label and id, as the doc's
`source_record_id` does, so this module can be removed without a migration in
the apps it reads, and an alert outlives the row it was raised on.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Alert` | One match of one rule version, identified by what it matched (`fingerprint`). |
| `AlertEvent` | Append-only trail of an alert: detection, then each reviewer decision. |
| `AlertQuerySet` | - |
| `AlertRecord` | One source row behind an alert, with the values the rule read from it then. |
| `ErpAccount` | One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync. |
| `RuleRun` | One rule a scan ran to the end. A rule switched off or failing in a scan has none, so the risk score |
| `RuleSetting` | What a reviewer set for one rule: on or off, and its numbers. A rule with no row runs on its defaults. |
| `ScanRun` | One run of every active rule: when, and how many matches and new alerts. |
| `SettingChange` | Append-only trail of every change to a rule's settings or to the sensitive accounts. |
| `Severity` | - |
| `Status` | The case states of the architecture doc §7.1, in the order a case moves. |

| Function | Ringkasan |
| :--- | :--- |
| `latest_scan` | - |
| `record` | Upsert one rule finding; returns True when it raised a new alert. |
| `subject` | Who a finding is about, from its first evidence row: the vendor, else the account, else the document. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACCOUNT_GROUPS` | - | - |
| `DECISIONS` | - | - |
| `OPEN_STATUSES` | - | - |

### `class fraud_detection.models.Alert`

```python
class Alert
```

**Bases:** `models.Model`

One match of one rule version, identified by what it matched (`fingerprint`).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `currency` | - | - |
| `detected_at` | - | - |
| `exposure` | - | - |
| `fingerprint` | - | - |
| `last_seen_at` | - | - |
| `objects` | - | - |
| `risk_score` | - | - |
| `rule` | - | The catalog entry this alert was raised by; None for a rule since removed. |
| `rule_key` | - | - |
| `rule_version` | - | - |
| `severity` | - | - |
| `status_label` | - | Label of `status`, which only `with_status()` annotates. |
| `summary` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `decide` | Record a reviewer's decision. The note is the reason, and it is required. |
| `evidence_version` | A hash of what the alert says and every row behind it, so an agent's reading of it can be dated. |

##### `decide`

```python
def decide(status, note, actor)
```

Record a reviewer's decision. The note is the reason, and it is required.

##### `evidence_version`

```python
def evidence_version(records=None)
```

A hash of what the alert says and every row behind it, so an agent's reading of it can be dated.

Reviewer decisions are left out: a decision changes what is done about the evidence, not the
evidence. Snapshots are hashed whole, sorted, though `record` never rewrites one: a rescan
that did would change the version instead of passing for the same evidence. `records` takes
the alert's rows when the caller already holds them.

### `class fraud_detection.models.AlertEvent`

```python
class AlertEvent
```

**Bases:** `models.Model`

Append-only trail of an alert: detection, then each reviewer decision.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actor` | - | - |
| `alert` | - | - |
| `created_at` | - | - |
| `note` | - | - |
| `status` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class fraud_detection.models.AlertQuerySet`

```python
class AlertQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `with_status` | Annotate `status`: the latest event's, so the trail is the only place it is written. |

##### `with_status`

```python
def with_status()
```

Annotate `status`: the latest event's, so the trail is the only place it is written.

### `class fraud_detection.models.AlertRecord`

```python
class AlertRecord
```

**Bases:** `models.Model`

One source row behind an alert, with the values the rule read from it then.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `alert` | - | - |
| `record_id` | - | - |
| `snapshot` | - | - |
| `source` | - | - |

### `class fraud_detection.models.ErpAccount`

```python
class ErpAccount
```

**Bases:** `models.Model`

One account of ERP's chart of accounts, synced; `sensitive` is ours and survives every sync.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `display_name` | - | The name with long digit runs (bank account numbers) cut to their last four, for screens and alerts. |
| `erp_id` | - | - |
| `group` | - | - |
| `name` | - | - |
| `named_closed` | - | The name says closed while ERP still holds the account active: worth a word before it is ticked. |
| `retired` | - | - |
| `sensitive` | - | - |
| `synced_at` | - | - |

### `class fraud_detection.models.RuleRun`

```python
class RuleRun
```

**Bases:** `models.Model`

One rule a scan ran to the end. A rule switched off or failing in a scan has none, so the risk score
does not read its alerts as no longer matched when they were simply not checked.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `rule_key` | - | - |
| `scan` | - | - |

### `class fraud_detection.models.RuleSetting`

```python
class RuleSetting
```

**Bases:** `models.Model`

What a reviewer set for one rule: on or off, and its numbers. A rule with no row runs on its defaults.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `enabled` | - | - |
| `params` | - | - |
| `rule_key` | - | - |

### `class fraud_detection.models.ScanRun`

```python
class ScanRun
```

**Bases:** `models.Model`

One run of every active rule: when, and how many matches and new alerts.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `created` | - | - |
| `finished_at` | - | - |
| `matched` | - | - |
| `started_at` | - | - |

### `class fraud_detection.models.SettingChange`

```python
class SettingChange
```

**Bases:** `models.Model`

Append-only trail of every change to a rule's settings or to the sensitive accounts.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `actor` | - | - |
| `after` | - | - |
| `before` | - | - |
| `created_at` | - | - |
| `note` | - | - |
| `rule_key` | - | - |
| `subject` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class fraud_detection.models.Severity`

```python
class Severity
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `HIGH` | - | - |
| `LOW` | - | - |
| `MEDIUM` | - | - |

### `class fraud_detection.models.Status`

```python
class Status
```

**Bases:** `models.TextChoices`

The case states of the architecture doc §7.1, in the order a case moves.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACTION_PENDING` | - | - |
| `CONFIRMED_CONTROL_BREACH` | - | - |
| `ESCALATED` | - | - |
| `INVESTIGATING` | - | - |
| `NEW` | - | - |
| `REFERRED` | - | - |
| `RESOLVED_LEGITIMATE` | - | - |
| `TRIAGE` | - | - |
| `WAITING_INFORMATION` | - | - |

### `fraud_detection.models.latest_scan`

```python
def fraud_detection.models.latest_scan()
```

### `fraud_detection.models.record`

```python
def fraud_detection.models.record(finding, now)
```

Upsert one rule finding; returns True when it raised a new alert.

### `fraud_detection.models.subject`

```python
def fraud_detection.models.subject(snapshot)
```

Who a finding is about, from its first evidence row: the vendor, else the account, else the document.

## `fraud_detection.views`

The alert queue, one alert with its evidence and trail, and each rule's settings.

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `account_mark` | Tick or untick one account as it is clicked, so nothing waits on a save button or a page change. |
| `accounts_sync` | - |
| `agent` | The Fraud Detection Agent's own cards, its Supervisor and its Manajer, one tab at a time. |
| `alert` | - |
| `alert_card` | - |
| `alert_rows` | - |
| `alerts` | - |
| `decide` | - |
| `evaluation` | `{rule key: {closed, legitimate, share}}`: how reviewers closed each rule's alerts, the rule's own |
| `manual` | The user manual, sent inline so the browser previews it. The top bar links here (`shell/_manual_link.html`). |
| `overview_page` | Where the findings stand: the figures, the review stages, the checks they come from, their age and outcome, |
| `rule` | - |
| `rule_states` | `{rule key: 'on' \| 'waiting' \| 'off'}`; GL-MAN-007 waits while no account is ticked. One answer for every screen. |
| `rule_update` | - |
| `rules` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACCOUNTS_PER_PAGE` | - | - |
| `APP_SLUG` | - | - |
| `DATE_KEYS` | - | - |
| `FIELDS` | - | - |
| `HINTS_BY_TITLE` | - | - |
| `MANUAL` | - | - |
| `MONEY_KEYS` | - | - |
| `QUEUE_ORDER` | - | - |
| `SOURCE_KINDS` | - | - |
| `SOURCE_LABELS` | - | - |
| `VALUE_LABELS` | - | - |
| `alert_table_spec` | - | - |

### `fraud_detection.views.account_mark`

```python
def fraud_detection.views.account_mark(request, pk)
```

Tick or untick one account as it is clicked, so nothing waits on a save button or a page change.

### `fraud_detection.views.accounts_sync`

```python
def fraud_detection.views.accounts_sync(request)
```

### `fraud_detection.views.agent`

```python
def fraud_detection.views.agent(request)
```

The Fraud Detection Agent's own cards, its Supervisor and its Manajer, one tab at a time.

### `fraud_detection.views.alert`

```python
def fraud_detection.views.alert(request, pk, form=None)
```

### `fraud_detection.views.alert_card`

```python
def fraud_detection.views.alert_card(request)
```

### `fraud_detection.views.alert_rows`

```python
def fraud_detection.views.alert_rows(request)
```

### `fraud_detection.views.alerts`

```python
def fraud_detection.views.alerts(request)
```

### `fraud_detection.views.decide`

```python
def fraud_detection.views.decide(request, pk)
```

### `fraud_detection.views.evaluation`

```python
def fraud_detection.views.evaluation()
```

`{rule key: {closed, legitimate, share}}`: how reviewers closed each rule's alerts, the rule's own
track record (doc §15, phase 3 "evaluasi"). `share` is the percent closed as legitimate, a false
positive by the reviewer's word; None before anything is closed.

### `fraud_detection.views.manual`

```python
def fraud_detection.views.manual(request)
```

The user manual, sent inline so the browser previews it. The top bar links here (`shell/_manual_link.html`).

### `fraud_detection.views.overview_page`

```python
def fraud_detection.views.overview_page(request)
```

Where the findings stand: the figures, the review stages, the checks they come from, their age and outcome,
the Supervisor's week, and who verified what.

### `fraud_detection.views.rule`

```python
def fraud_detection.views.rule(request, key, form=None)
```

### `fraud_detection.views.rule_states`

```python
def fraud_detection.views.rule_states()
```

`{rule key: 'on' | 'waiting' | 'off'}`; GL-MAN-007 waits while no account is ticked. One answer for every screen.

### `fraud_detection.views.rule_update`

```python
def fraud_detection.views.rule_update(request, key)
```

### `fraud_detection.views.rules`

```python
def fraud_detection.views.rules(request)
```
