# financing_partner

## `financing_partner.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `FinancialInstitution` | Registry of certified funding partners (Banks, Escrow Consortiums, State Funds). |
| `ProjectFinancingFacility` | Binds the Yard, a Project, and a Bank into an allocated, ring-fenced credit line. |
| `SupplyChainFinancingTranche` | Individual transactional funding items. Tracks factoring or L/C drawdowns |

### `class financing_partner.models.FinancialInstitution`

```python
class FinancialInstitution
```

**Bases:** `models.Model`

Registry of certified funding partners (Banks, Escrow Consortiums, State Funds).

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `available_credit_facility` | - | - |
| `currency` | - | - |
| `fi_code` | - | - |
| `is_active` | - | - |
| `name` | - | - |

### `class financing_partner.models.ProjectFinancingFacility`

```python
class ProjectFinancingFacility
```

**Bases:** `models.Model`

Binds the Yard, a Project, and a Bank into an allocated, ring-fenced credit line.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `facility_expiry_date` | - | - |
| `facility_start_date` | - | - |
| `financial_institution` | - | - |
| `interest_rate_per_annum` | - | - |
| `project` | - | - |
| `remaining_headroom` | - | - |
| `total_approved_limit` | - | - |
| `utilized_amount` | - | Funding of the tranches still drawing on the line; settled and rejected ones gave it back. |

### `class financing_partner.models.SupplyChainFinancingTranche`

```python
class SupplyChainFinancingTranche
```

**Bases:** `models.Model`

Individual transactional funding items. Tracks factoring or L/C drawdowns 
for a single component procurement track.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DRAWING_STATUSES` | - | - |
| `FINANCE_STATUS_CHOICES` | - | - |
| `FINANCE_TYPE_CHOICES` | - | - |
| `created_at` | - | - |
| `currency` | - | - |
| `facility` | - | - |
| `financing_type` | - | - |
| `funding_amount` | - | - |
| `price_deal` | - | - |
| `purchase_order` | - | - |
| `scm_requirement` | - | - |
| `status` | - | - |
| `vendor_disbursement_date` | - | - |
| `yard_maturity_date` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |
| `save` | - |

##### `clean`

```python
def clean()
```

##### `save`

```python
def save(*args, **kwargs)
```

## `financing_partner.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `SCFPortalView` | - |
| `SCFTrancheActionView` | - |

### `class financing_partner.views.SCFPortalView`

```python
class SCFPortalView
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

### `class financing_partner.views.SCFTrancheActionView`

```python
class SCFTrancheActionView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply` | Move `tranche` one step; utilisation follows from the tranche statuses. |
| `post` | - |

##### `apply`

```python
def apply(tranche, action)
```

Move `tranche` one step; utilisation follows from the tranche statuses.

##### `post`

```python
def post(request)
```
