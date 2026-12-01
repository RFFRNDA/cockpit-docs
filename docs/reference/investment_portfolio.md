# investment_portfolio

## `investment_portfolio.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Dividend` | - |
| `Investment` | - |
| `WalletEntry` | One movement of an investor's wallet; the balance is the sum of the rows. |

### `class investment_portfolio.models.Dividend`

```python
class Dividend
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `investment_project` | - | - |
| `investor` | - | - |
| `payment_date` | - | - |
| `status` | - | - |

### `class investment_portfolio.models.Investment`

```python
class Investment
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `amount` | - | - |
| `created_at` | - | - |
| `investment_project` | - | - |
| `investment_round` | - | - |
| `investor` | - | - |
| `shares` | - | Percent of the campaign's funding target this investment holds (1.5 is 1.5%). |

### `class investment_portfolio.models.WalletEntry`

```python
class WalletEntry
```

**Bases:** `models.Model`

One movement of an investor's wallet; the balance is the sum of the rows.

Amounts are signed (credit positive) and in the investor's
`wallet_currency`. The wallet used to be one stored number that views
moved with float arithmetic, with no history behind it.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ADJUSTMENT` | - | - |
| `DEPOSIT` | - | - |
| `INVESTMENT` | - | - |
| `KIND_CHOICES` | - | - |
| `OPENING` | - | - |
| `amount` | - | - |
| `created_at` | - | - |
| `investment` | - | - |
| `investor` | - | - |
| `kind` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `debit_for` | Take `investment` out of its investor's wallet, converted on the investment date. |

##### `debit_for`

```python
def debit_for(investment)
```

Take `investment` out of its investor's wallet, converted on the investment date.

Raises ValidationError (`no_rate`, `not_positive`, `insufficient_balance`)
and writes nothing. The investor row is locked first, so two investments
cannot both pass the balance check on the same money.

## `investment_portfolio.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AddWalletFundsView` | - |
| `PortfolioDashboardView` | - |

| Function | Ringkasan |
| :--- | :--- |
| `returns_by_project` | Paid dividends per campaign, with their yield on what was invested there. |

### `class investment_portfolio.views.AddWalletFundsView`

```python
class AddWalletFundsView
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

### `class investment_portfolio.views.PortfolioDashboardView`

```python
class PortfolioDashboardView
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

### `investment_portfolio.views.returns_by_project`

```python
def investment_portfolio.views.returns_by_project(investments, dividends)
```

Paid dividends per campaign, with their yield on what was invested there.

Replaces the ROIHistory table, which only seed data wrote and which could
disagree with the dividends it summarised.
