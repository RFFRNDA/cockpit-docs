# account_receivable

## `account_receivable.models`

Customer invoices, credit notes and receivable entries from ERP, with the receivable lines they open and what
settled them, and the follow-ups people record while collecting.

Every model but `FollowUp`, `Collection` (with its `CollectionPaper`) and `FlagReview` is written by `etl_ar_invoice`
and nothing else: no row is typed in by hand, so the ERP id is the identity of each row and no source marker table (as
`integration.models.ERPSourceBase`) is needed. Those are typed by people and point at the ERP document by its id, so they
outlive the sync deleting and remaking the row.

Nothing derivable is stored. What an invoice still owes, its total, its due date and whether it is paid are read
from its lines and their settlements (`InvoiceQuerySet.with_figures`, `aging`).

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Collection` | What treasury keeps about collecting one document that ERP does not hold: who answers for it, when and how |
| `CollectionPaper` | One billing paper the customer has for a document, and the day it reached that point. |
| `Customer` | One ERP commercial partner: a company with all its contacts, as ERP puts it on the receivable lines. |
| `FlagReview` | Someone checked one flag of the watchlist on one document and said why it may stand. |
| `FollowUp` | One entry in the log of collecting a document: a contact with the customer and what they promised, or an |
| `Invoice` | A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked |
| `InvoiceQuerySet` | - |
| `Project` | One ERP project an invoice line is booked to. Its own thin dictionary, as `account_payable.Project`. |
| `ReceivableLine` | One receivable line of an invoice: a term of its payment, due on its own date. |
| `Settlement` | One ERP partial reconcile as it touches one receivable line. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `NO_STAGE_LABEL` | - | - |
| `STAGE_NUMBER` | - | - |
| `ZERO` | - | - |

### `class account_receivable.models.Collection`

```python
class Collection
```

**Bases:** `models.Model`

What treasury keeps about collecting one document that ERP does not hold: who answers for it, when and how
much it expects in, which billing papers the customer has, and how likely it is to be paid.

One row per document, made on its first save, and tied to it by its ERP id as `FollowUp`, so it outlives the sync.
What happened when is in the follow-ups; this holds only where things stand.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `expected_amount` | - | - |
| `expected_on` | - | - |
| `invoice` | - | - |
| `objects` | - | - |
| `paper_dates` | - | `[(paper key, label, date or None)]` for every paper of `CollectionPaper.PAPERS`, in that order. |
| `person_in_charge` | - | - |
| `risk` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `set_papers` | Bring the papers to `dates`, `{paper key: date or None}`: a date writes its row, None deletes it. |

##### `set_papers`

```python
def set_papers(dates)
```

Bring the papers to `dates`, `{paper key: date or None}`: a date writes its row, None deletes it.

Row by row, never in bulk: `CollectionPaper` is in the audit log, whose signals a bulk write skips. The
lock on this row keeps two writers from both creating the same paper.

### `class account_receivable.models.CollectionPaper`

```python
class CollectionPaper
```

**Bases:** `models.Model`

One billing paper the customer has for a document, and the day it reached that point.

A row per paper, so a paper is added to `PAPERS` without a migration, and one that needs a number or a file of
its own takes a column here. `paper` is a key of `PAPERS`, checked by the form as `FlagReview.rule` is.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `PAPERS` | - | - |
| `collection` | - | - |
| `happened_on` | - | - |
| `objects` | - | - |
| `paper` | - | - |

### `class account_receivable.models.Customer`

```python
class Customer
```

**Bases:** `models.Model`

One ERP commercial partner: a company with all its contacts, as ERP puts it on the receivable lines.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |
| `objects` | - | - |
| `partner_id` | - | - |

### `class account_receivable.models.FlagReview`

```python
class FlagReview
```

**Bases:** `models.Model`

Someone checked one flag of the watchlist on one document and said why it may stand.

A reviewed flag stops counting on the overview and in the filter until it is reopened, which deletes the review;
both are kept in the audit log. Tied to the ERP document by its id, as `FollowUp`, so it outlives the sync.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `invoice` | - | - |
| `objects` | - | - |
| `reason` | - | - |
| `reviewed_at` | - | - |
| `reviewed_by` | - | - |
| `rule` | - | - |

### `class account_receivable.models.FollowUp`

```python
class FollowUp
```

**Bases:** `models.Model`

One entry in the log of collecting a document: a contact with the customer and what they promised, or an
internal note, which may move the document to another stage without anyone being contacted.

Tied to the ERP document by its id rather than to the local row: the sync deletes and remakes a document's row
when ERP sends it back to draft and posts it again, and the record of who was called and what was promised must
survive that. A follow-up whose document is gone from ERP stays, and shows again if the document comes back.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assignee` | - | - |
| `author` | - | - |
| `created_at` | - | - |
| `happened_on` | - | - |
| `invoice` | - | - |
| `kind` | - | - |
| `next_action_on` | - | - |
| `note` | - | - |
| `objects` | - | - |
| `promised_amount` | - | - |
| `promised_on` | - | - |
| `stage` | - | - |

### `class account_receivable.models.Invoice`

```python
class Invoice
```

**Bases:** `models.Model`

A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked
by hand (an opening balance, a manual entry, a receipt not matched to an invoice). One that ERP no longer holds as
posted, or an entry that no longer owes anything, is deleted by the sync.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `currency` | - | - |
| `customer` | - | - |
| `date` | - | - |
| `invoice_date` | - | - |
| `kind` | - | - |
| `move_id` | - | - |
| `number` | - | - |
| `objects` | - | - |
| `project` | - | - |
| `stage_label` | - | What collecting it last reached, from the `stage` that `followups.latest_stage` annotates. A blank here |
| `stage_number` | - | The number the heatmap draws for `stage_label`: 0 before any follow-up. |

### `class account_receivable.models.InvoiceQuerySet`

```python
class InvoiceQuerySet
```

**Bases:** `GuardedQuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `open` | Still owing something, either way: a credit note not yet used is open too. Needs `with_figures`. |
| `paid` | - |
| `with_figures` | Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`. |

##### `open`

```python
def open()
```

Still owing something, either way: a credit note not yet used is open too. Needs `with_figures`.

##### `paid`

```python
def paid()
```

##### `with_figures`

```python
def with_figures(as_of=None)
```

Adds `total` (IDR), `total_currency`, `settled`, `remaining` (IDR) and `due_date`.

Each sum is its own subquery. Summing lines and settlements through one join would count a line's balance
once per settlement on it.

### `class account_receivable.models.Project`

```python
class Project
```

**Bases:** `models.Model`

One ERP project an invoice line is booked to. Its own thin dictionary, as `account_payable.Project`.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `name` | - | - |
| `objects` | - | - |
| `project_id` | - | - |

### `class account_receivable.models.ReceivableLine`

```python
class ReceivableLine
```

**Bases:** `models.Model`

One receivable line of an invoice: a term of its payment, due on its own date.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount_currency` | - | - |
| `balance` | - | - |
| `date_maturity` | - | - |
| `invoice` | - | - |
| `line_id` | - | - |
| `objects` | - | - |

### `class account_receivable.models.Settlement`

```python
class Settlement
```

**Bases:** `models.Model`

One ERP partial reconcile as it touches one receivable line.

A credit note used against an invoice is one partial touching two tracked lines, so it is two rows here, one per
line. `amount` is signed from the line's side (+ on its debit side, - on its credit side), which makes a line's
remaining `balance - sum(amount)` on an invoice and on a credit note alike, as ERP computes it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `counterpart_date` | - | - |
| `counterpart_number` | - | - |
| `date` | - | - |
| `kind` | - | - |
| `line` | - | - |
| `objects` | - | - |
| `reconcile_id` | - | - |

## `account_receivable.views`

Account Receivable pages: the overview, the invoice list, the aging per customer, one invoice, and the ERP sync.

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `InvoiceAge` | The aging's groups, read off the open terms, so a cell of the stage heatmap opens the documents it counts. |
| `InvoiceFlag` | The rules of the watchlist, so a flag counted on the overview opens the very invoices it counts. |
| `InvoiceStage` | The stage a document's latest follow-up reached, or none yet. Needs the `stage` annotation. |
| `InvoiceStatus` | Open, overdue or paid: read off what an invoice still owes today, which is not a column of its own. |

| Function | Ringkasan |
| :--- | :--- |
| `agent` | The AR Agent block: its report as cards, its Supervisor, its Manajer and the analytics, one tab at a time. |
| `agent_figure` | The rows one figure of an AR Agent card was counted from, the columns it reads highlighted. |
| `agent_stage` | The documents one collection stage of one period counts, which the stages tile's proof and bar open. |
| `aging` | - |
| `aging_excel` | The aging per customer on the date asked, every customer. |
| `ar_sync_erp` | Pull the invoices from ERP now. Only starts the run, which outlives this request. |
| `ar_sync_erp_status` | - |
| `ar_sync_schedule` | - |
| `invoice_detail` | One document: its figures, its terms and what settled them, its flags and its follow-ups. |
| `invoice_excel` | The invoice list as the filters narrow it, every page of it. |
| `invoice_list` | - |
| `invoice_rows` | The invoice table on its own, fetched a page at a time. |
| `last_pulled` | When the invoices last came from ERP, by the Sync button or by the scheduled run, in local time. |
| `may` | Holds `action` on one activity of the module (`rbac.FOLLOW_UPS`, `COLLECTION`, `FLAGS`), as Access Control |
| `overview` | Where the receivables stand today, what should come in next, and what in them looks wrong. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `AGES` | - | - |
| `CHOICES_BY_ID` | - | - |
| `STATUSES` | - | - |
| `TOP_CUSTOMERS` | - | - |
| `aging_table_spec` | - | - |
| `invoice_table_spec` | - | - |

### `class account_receivable.views.InvoiceAge`

```python
class InvoiceAge(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The aging's groups, read off the open terms, so a cell of the stage heatmap opens the documents it counts.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_receivable.views.InvoiceFlag`

```python
class InvoiceFlag(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The rules of the watchlist, so a flag counted on the overview opens the very invoices it counts.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_receivable.views.InvoiceStage`

```python
class InvoiceStage(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

The stage a document's latest follow-up reached, or none yet. Needs the `stage` annotation.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `class account_receivable.views.InvoiceStatus`

```python
class InvoiceStatus(param, *, choices=None, related_model=None, max_options=None, none_found='', **kwargs)
```

**Bases:** `Choice`

Open, overdue or paid: read off what an invoice still owes today, which is not a column of its own.

Outstanding is a term still owing, as the overview's card counts it. A credit or receipt not yet used is not:
the watchlist's flags open those.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | - |

##### `apply`

```python
def apply(queryset, value)
```

### `account_receivable.views.agent`

```python
def account_receivable.views.agent(request)
```

The AR Agent block: its report as cards, its Supervisor, its Manajer and the analytics, one tab at a time.

### `account_receivable.views.agent_figure`

```python
def account_receivable.views.agent_figure(request, pk, section, index)
```

The rows one figure of an AR Agent card was counted from, the columns it reads highlighted.

### `account_receivable.views.agent_stage`

```python
def account_receivable.views.agent_stage(request, period, stage)
```

The documents one collection stage of one period counts, which the stages tile's proof and bar open.

### `account_receivable.views.aging`

```python
def account_receivable.views.aging(request)
```

### `account_receivable.views.aging_excel`

```python
def account_receivable.views.aging_excel(request)
```

The aging per customer on the date asked, every customer.

### `account_receivable.views.ar_sync_erp`

```python
def account_receivable.views.ar_sync_erp(request)
```

Pull the invoices from ERP now. Only starts the run, which outlives this request.

### `account_receivable.views.ar_sync_erp_status`

```python
def account_receivable.views.ar_sync_erp_status(request)
```

### `account_receivable.views.ar_sync_schedule`

```python
def account_receivable.views.ar_sync_schedule(request)
```

### `account_receivable.views.invoice_detail`

```python
def account_receivable.views.invoice_detail(request, pk, **extra)
```

One document: its figures, its terms and what settled them, its flags and its follow-ups.

`extra` carries a form that came back with errors, so the page shows it as it was typed.

### `account_receivable.views.invoice_excel`

```python
def account_receivable.views.invoice_excel(request)
```

The invoice list as the filters narrow it, every page of it.

### `account_receivable.views.invoice_list`

```python
def account_receivable.views.invoice_list(request)
```

### `account_receivable.views.invoice_rows`

```python
def account_receivable.views.invoice_rows(request)
```

The invoice table on its own, fetched a page at a time.

### `account_receivable.views.last_pulled`

```python
def account_receivable.views.last_pulled()
```

When the invoices last came from ERP, by the Sync button or by the scheduled run, in local time.

A run that failed sets its finish time too, so only one that ended done counts as a pull.

### `account_receivable.views.may`

```python
def account_receivable.views.may(user, scope, action)
```

Holds `action` on one activity of the module (`rbac.FOLLOW_UPS`, `COLLECTION`, `FLAGS`), as Access Control
gives it. The middleware asks the same of the route; the page asks it to draw only what will be allowed.

### `account_receivable.views.overview`

```python
def account_receivable.views.overview(request)
```

Where the receivables stand today, what should come in next, and what in them looks wrong.
