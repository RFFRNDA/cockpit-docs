# payment_gateway

## `payment_gateway.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CreditFacility` | A vendor's credit line. Usage is the approved financing drawn on it and not yet repaid. |
| `Invoice` | - |
| `InvoiceFinance` | - |
| `PaymentTransaction` | - |
| `PurchaseOrderFinance` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `DRAWING_STATUSES` | - | - |

### `class payment_gateway.models.CreditFacility`

```python
class CreditFacility
```

**Bases:** `models.Model`

A vendor's credit line. Usage is the approved financing drawn on it and not yet repaid.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `bank_name` | - | - |
| `interest_rate` | - | - |
| `limit_amount` | - | - |
| `used_amount` | - | - |
| `vendor_name` | - | - |

### `class payment_gateway.models.Invoice`

```python
class Invoice
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `due_date` | - | - |
| `invoice_number` | - | - |
| `issue_date` | - | - |
| `project` | - | - |
| `status` | - | - |
| `vendor_name` | - | - |

### `class payment_gateway.models.InvoiceFinance`

```python
class InvoiceFinance
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `approved_amount` | - | - |
| `created_at` | - | - |
| `credit_facility` | - | - |
| `invoice` | - | - |
| `requested_amount` | - | - |
| `status` | - | - |

### `class payment_gateway.models.PaymentTransaction`

```python
class PaymentTransaction
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `METHOD_CHOICES` | - | - |
| `STATUS_CHOICES` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `investor_name` | - | - |
| `payment_method` | - | - |
| `reference_id` | - | - |
| `transaction_status` | - | - |
| `vendor_name` | - | - |

### `class payment_gateway.models.PurchaseOrderFinance`

```python
class PurchaseOrderFinance
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `approved_amount` | - | - |
| `created_at` | - | - |
| `credit_facility` | - | - |
| `po_amount` | - | - |
| `po_number` | - | - |
| `project` | - | - |
| `requested_finance_amount` | - | - |
| `status` | - | - |
| `vendor_name` | - | - |

## `payment_gateway.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `ApproveFinanceView` | Approve a financing request. Its approved amount counts against its facility's |
| `PaymentsDashboardView` | - |
| `RequestPoFinanceView` | - |
| `SubmitInvoiceView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `random_date_offset` | - |

### `class payment_gateway.views.ApproveFinanceView`

```python
class ApproveFinanceView
```

**Bases:** `View`

Approve a financing request. Its approved amount counts against its facility's
`used_amount` through the `credit_facility` FK, so a request without one is refused.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class payment_gateway.views.PaymentsDashboardView`

```python
class PaymentsDashboardView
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

### `class payment_gateway.views.RequestPoFinanceView`

```python
class RequestPoFinanceView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `class payment_gateway.views.SubmitInvoiceView`

```python
class SubmitInvoiceView
```

**Bases:** `View`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request)
```

### `payment_gateway.views.random_date_offset`

```python
def payment_gateway.views.random_date_offset(days_offset)
```
