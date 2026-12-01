# escrow

## `escrow.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `EscrowAccount` | One campaign's escrow pool. Its balance is read from `EscrowTransaction`, never stored. |
| `EscrowTransaction` | - |
| `MilestonePayment` | - |
| `PaymentApproval` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `LEDGER_SUM` | - | - |

### `class escrow.models.EscrowAccount`

```python
class EscrowAccount
```

**Bases:** `models.Model`

One campaign's escrow pool. Its balance is read from `EscrowTransaction`, never stored.

`balance` and `held_amount` used to be columns: views added to and
subtracted from `balance` beside the ledger rows, and nothing wrote
`held_amount` except seed data.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `balance` | - | The sum of the ledger's signed amounts. |
| `created_at` | - | - |
| `held_amount` | - | Milestone payments approved and not yet released. |
| `investment_project` | - | - |
| `status` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `release` | Pay `milestone` out of this account, checked against the ledger balance. |

##### `release`

```python
def release(milestone)
```

Pay `milestone` out of this account, checked against the ledger balance.

The account row is locked before the balance is read, so two approvals
cannot both pass the check on the same money. Raises ValidationError
(`not_releasable`, `insufficient_escrow`) and writes nothing.

### `class escrow.models.EscrowTransaction`

```python
class EscrowTransaction
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `OUTFLOWS` | - | - |
| `TYPE_CHOICES` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `description` | - | - |
| `escrow_account` | - | - |
| `investment` | - | - |
| `milestone_payment` | - | - |
| `signed_amount` | - | What this row adds to the pool's balance. |
| `transaction_type` | - | - |

### `class escrow.models.MilestonePayment`

```python
class MilestonePayment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `escrow_account` | - | - |
| `milestone_name` | - | - |
| `package` | - | - |
| `status` | - | - |
| `task_register` | - | - |
| `updated_at` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `clean` | - |

##### `clean`

```python
def clean()
```

### `class escrow.models.PaymentApproval`

```python
class PaymentApproval
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `approved_at` | - | - |
| `approved_by` | - | - |
| `comments` | - | - |
| `milestone_payment` | - | - |

## `escrow.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ApproveMilestonePaymentView` | Release a milestone's amount from escrow. The package it pays for reads DISBURSED through its FK. |
| `EscrowDashboardView` | - |
| `VerifyMilestoneView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `get_admin_user` | - |

### `class escrow.views.ApproveMilestonePaymentView`

```python
class ApproveMilestonePaymentView
```

**Bases:** `View`

Release a milestone's amount from escrow. The package it pays for reads DISBURSED through its FK.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class escrow.views.EscrowDashboardView`

```python
class EscrowDashboardView
```

**Bases:** `TemplateView`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `template_name` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `get_context_data` | - |

##### `get_context_data`

```python
def get_context_data(**kwargs)
```

### `class escrow.views.VerifyMilestoneView`

```python
class VerifyMilestoneView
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

### `escrow.views.get_admin_user`

```python
def escrow.views.get_admin_user()
```
