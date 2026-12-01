# risk_engine

## `risk_engine.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `AISuggestion` | - |
| `RiskAssessment` | One run of the risk engine. A project's risk history is its assessments by date. |
| `RiskFactor` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `RATING_CEILINGS` | - | - |

### `class risk_engine.models.AISuggestion`

```python
class AISuggestion
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `confidence_level` | - | - |
| `created_at` | - | - |
| `investment_project` | - | - |
| `mitigation_action` | - | - |
| `suggestion_text` | - | - |

### `class risk_engine.models.RiskAssessment`

```python
class RiskAssessment
```

**Bases:** `models.Model`

One run of the risk engine. A project's risk history is its assessments by date.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `assessment_date` | - | - |
| `cash_flow_risk` | - | - |
| `cost_risk` | - | - |
| `delay_risk` | - | - |
| `engineering_risk` | - | - |
| `investment_project` | - | - |
| `investment_score` | - | Letter rating of `overall_score`. |
| `overall_score` | - | - |
| `quality_risk` | - | - |
| `vendor_risk` | - | - |

### `class risk_engine.models.RiskFactor`

```python
class RiskFactor
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `impact_score` | - | - |
| `name` | - | - |
| `risk_assessment` | - | - |

## `risk_engine.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `RiskDashboardView` | - |
| `TriggerRiskReassessmentView` | - |

### `class risk_engine.views.RiskDashboardView`

```python
class RiskDashboardView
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

### `class risk_engine.views.TriggerRiskReassessmentView`

```python
class TriggerRiskReassessmentView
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
