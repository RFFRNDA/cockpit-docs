# investment_marketplace

## `investment_marketplace.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `FundingAdjustment` | A signed amount counted into a campaign's funding total, and into its round's when it has one. |
| `InvestmentProject` | A funding campaign for one purchase order. |
| `InvestmentProjectQuerySet` | - |
| `InvestmentRound` | One tranche of a campaign. CLOSED is read from its investments and adjustments, not stored. |
| `Investor` | - |
| `Package` | A cost line of a campaign. Its status is read from the milestone payments linked to it. |
| `ProjectQA` | A question on a campaign. Whoever answers speaks for the campaign's vendor, read from the campaign. |

| Function | Ringkasan |
| :--- | :--- |
| `amount_total_by` | Subquery: total `amount` of the `rows` whose `link` points at the outer row, zero when none do. |
| `purchase_order_amount` | Total value of a PO: required quantity x final unit price. |
| `sum_amount` | Total `amount` of a queryset, zero when it is empty. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `MONEY` | - | - |
| `ZERO` | - | - |

### `class investment_marketplace.models.FundingAdjustment`

```python
class FundingAdjustment
```

**Bases:** `models.Model`

A signed amount counted into a campaign's funding total, and into its round's when it has one.

Written by investment_marketplace/0011 where a stored `funding_received` or
`raised_amount` differed from the sum of its investments, so the figure
people had been shown did not move when totals became sums. `reason` says
which stored figure it reconciles.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `created_at` | - | - |
| `investment_project` | - | - |
| `investment_round` | - | - |
| `reason` | - | - |

### `class investment_marketplace.models.InvestmentProject`

```python
class InvestmentProject
```

**Bases:** `models.Model`

A funding campaign for one purchase order.

`status` holds only the workflow step someone chose. "Fully funded" is not
stored: it is `funding_stage`, read from the investments and the funding
adjustments, because a stored total and a stored FUNDED drifted from the
rows they summarised.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CURRENCY_CHOICES` | - | - |
| `FUNDED` | - | - |
| `FUNDED_LABEL` | - | - |
| `RISK_LEVELS` | - | - |
| `STATUS_CHOICES` | - | - |
| `campaign_period` | - | - |
| `component` | - | - |
| `created_at` | - | - |
| `currency` | - | - |
| `currency_symbol` | - | - |
| `description` | - | - |
| `end_date` | - | - |
| `funding_received` | - | Investments plus funding adjustments, rounds included. |
| `funding_stage` | - | `status`, except an ACTIVE campaign whose funding reaches the target reads FUNDED. |
| `funding_target` | - | - |
| `goods_receipt_status` | - | - |
| `invoice_status` | - | - |
| `lead_time` | - | - |
| `minimum_ticket` | - | - |
| `objects` | - | - |
| `payment_status` | - | - |
| `po_amount` | - | - |
| `progress_percentage` | - | - |
| `project` | - | - |
| `project_name` | - | - |
| `purchase_order` | - | - |
| `risk_level` | - | - |
| `roi_estimation` | - | - |
| `shipment_status` | - | - |
| `start_date` | - | - |
| `status` | - | - |
| `target_arrival_date` | - | - |
| `title` | - | - |
| `updated_at` | - | - |
| `vendor` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `get_funding_stage_display` | - |
| `save` | - |

##### `clean`

```python
def clean()
```

##### `get_funding_stage_display`

```python
def get_funding_stage_display()
```

##### `save`

```python
def save(*args, **kwargs)
```

### `class investment_marketplace.models.InvestmentProjectQuerySet`

```python
class InvestmentProjectQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `in_funding_stage` | Campaigns whose `funding_stage` is `stage`, in the one query that lists them. |
| `with_funding` | Annotate the total that `funding_received` reads, one query for a list. |

##### `in_funding_stage`

```python
def in_funding_stage(stage)
```

Campaigns whose `funding_stage` is `stage`, in the one query that lists them.

The FUNDED rule of `InvestmentProject.funding_stage` is written again here in SQL;
`test_query_debt` pins the two to the same answer for every stage.

##### `with_funding`

```python
def with_funding()
```

Annotate the total that `funding_received` reads, one query for a list.

### `class investment_marketplace.models.InvestmentRound`

```python
class InvestmentRound
```

**Bases:** `models.Model`

One tranche of a campaign. CLOSED is read from its investments and adjustments, not stored.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CLOSED` | - | - |
| `CLOSED_LABEL` | - | - |
| `STATUS_CHOICES` | - | - |
| `end_date` | - | - |
| `funding_stage` | - | - |
| `investment_project` | - | - |
| `raised_amount` | - | - |
| `round_name` | - | - |
| `start_date` | - | - |
| `status` | - | - |
| `target_amount` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_funding_stage_display` | - |

##### `get_funding_stage_display`

```python
def get_funding_stage_display()
```

### `class investment_marketplace.models.Investor`

```python
class Investor
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DEFAULT_WALLET_CURRENCY` | - | - |
| `INVESTOR_TYPES` | - | - |
| `KYC_CHOICES` | - | - |
| `company_name` | - | - |
| `created_at` | - | - |
| `investor_type` | - | - |
| `kyc_status` | - | - |
| `user` | - | - |
| `wallet_balance` | - | - |
| `wallet_currency` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `class investment_marketplace.models.Package`

```python
class Package
```

**Bases:** `models.Model`

A cost line of a campaign. Its status is read from the milestone payments linked to it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_LABELS` | - | - |
| `cost` | - | - |
| `description` | - | - |
| `investment_project` | - | - |
| `name` | - | - |
| `status` | - | DISBURSED once a linked milestone is paid out, ALLOCATED while one is approved. |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_status_display` | - |

##### `get_status_display`

```python
def get_status_display()
```

### `class investment_marketplace.models.ProjectQA`

```python
class ProjectQA
```

**Bases:** `models.Model`

A question on a campaign. Whoever answers speaks for the campaign's vendor, read from the campaign.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `answer_text` | - | - |
| `created_at` | - | - |
| `investment_project` | - | - |
| `investor` | - | - |
| `question_text` | - | - |
| `updated_at` | - | - |

### `investment_marketplace.models.amount_total_by`

```python
def investment_marketplace.models.amount_total_by(rows, link)
```

Subquery: total `amount` of the `rows` whose `link` points at the outer row, zero when none do.

### `investment_marketplace.models.purchase_order_amount`

```python
def investment_marketplace.models.purchase_order_amount(purchase_order)
```

Total value of a PO: required quantity x final unit price.

### `investment_marketplace.models.sum_amount`

```python
def investment_marketplace.models.sum_amount(rows)
```

Total `amount` of a queryset, zero when it is empty.

## `investment_marketplace.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AnswerQuestionView` | - |
| `AskQuestionView` | - |
| `CampaignAdminListView` | - |
| `CampaignCreateView` | - |
| `CampaignDeleteView` | - |
| `CampaignDetailView` | - |
| `CampaignUpdateView` | - |
| `ChangeSimulatedInvestorView` | - |
| `InvestActionView` | Invest from the simulated investor's wallet into a campaign. |
| `InvestorAdminListView` | - |
| `InvestorCreateView` | - |
| `InvestorDeleteView` | - |
| `InvestorUpdateView` | - |
| `MarketplaceDashboardView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `get_current_investor` | - |
| `get_purchase_orders` | - |

### `class investment_marketplace.views.AnswerQuestionView`

```python
class AnswerQuestionView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk, qa_pk)
```

### `class investment_marketplace.views.AskQuestionView`

```python
class AskQuestionView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class investment_marketplace.views.CampaignAdminListView`

```python
class CampaignAdminListView
```

**Bases:** `ListView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `queryset` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.CampaignCreateView`

```python
class CampaignCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.CampaignDeleteView`

```python
class CampaignDeleteView
```

**Bases:** `RefuseProtectedDeleteMixin`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class investment_marketplace.views.CampaignDetailView`

```python
class CampaignDetailView
```

**Bases:** `DetailView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.CampaignUpdateView`

```python
class CampaignUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.ChangeSimulatedInvestorView`

```python
class ChangeSimulatedInvestorView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get` | - |

##### `get`

```python
def get(request)
```

### `class investment_marketplace.views.InvestActionView`

```python
class InvestActionView
```

**Bases:** `View`

Invest from the simulated investor's wallet into a campaign.

Campaign totals, round totals, the escrow balance and the wallet balance are
all sums of the rows written here, so nothing is incremented in place. The
campaign row is locked first: investments in one campaign go one at a time,
and a round cannot be closed by one request while another still reads it open.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |
| `selected_round` | The posted round, else the first active round that is not yet full. |

##### `post`

```python
def post(request, pk)
```

##### `selected_round`

```python
def selected_round(campaign, round_id)
```

The posted round, else the first active round that is not yet full.

### `class investment_marketplace.views.InvestorAdminListView`

```python
class InvestorAdminListView
```

**Bases:** `ListView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.InvestorCreateView`

```python
class InvestorCreateView
```

**Bases:** `CreateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.InvestorDeleteView`

```python
class InvestorDeleteView
```

**Bases:** `RefuseProtectedDeleteMixin`, `DeleteView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_success_url` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_success_url`

```python
def get_success_url()
```

### `class investment_marketplace.views.InvestorUpdateView`

```python
class InvestorUpdateView
```

**Bases:** `UpdateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `form_class` | - | - |
| `model` | - | - |
| `success_url` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class investment_marketplace.views.MarketplaceDashboardView`

```python
class MarketplaceDashboardView
```

**Bases:** `ListView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `context_object_name` | - | - |
| `model` | - | - |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |
| `get_queryset` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

##### `get_queryset`

```python
def get_queryset()
```

### `investment_marketplace.views.get_current_investor`

```python
def investment_marketplace.views.get_current_investor(request)
```

### `investment_marketplace.views.get_purchase_orders`

```python
def investment_marketplace.views.get_purchase_orders(request)
```
