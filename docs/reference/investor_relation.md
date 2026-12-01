# investor_relation

## `investor_relation.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `Announcement` | - |
| `DocumentApproval` | - |
| `DocumentAuditTrail` | - |
| `DocumentVersion` | - |
| `FAQ` | - |
| `InvestmentDocument` | - |
| `InvestorQuestion` | - |
| `InvestorResponse` | - |
| `Meeting` | - |
| `Vote` | One account's vote on one proposal. |
| `VotingProposal` | - |
| `VotingProposalQuerySet` | - |

### `class investor_relation.models.Announcement`

```python
class Announcement
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CATEGORY_CHOICES` | - | - |
| `category` | - | - |
| `content` | - | - |
| `published_date` | - | - |
| `title` | - | - |

### `class investor_relation.models.DocumentApproval`

```python
class DocumentApproval
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `STATUS_CHOICES` | - | - |
| `approved_at` | - | - |
| `approved_by` | - | - |
| `comments` | - | - |
| `document` | - | - |
| `status` | - | - |

### `class investor_relation.models.DocumentAuditTrail`

```python
class DocumentAuditTrail
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACTION_CHOICES` | - | - |
| `action` | - | - |
| `details` | - | - |
| `document` | - | - |
| `timestamp` | - | - |
| `user` | - | - |

### `class investor_relation.models.DocumentVersion`

```python
class DocumentVersion
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `document` | - | - |
| `file` | - | - |
| `uploaded_at` | - | - |
| `version_number` | - | - |

### `class investor_relation.models.FAQ`

```python
class FAQ
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `answer` | - | - |
| `question` | - | - |

### `class investor_relation.models.InvestmentDocument`

```python
class InvestmentDocument
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CATEGORY_CHOICES` | - | - |
| `ai_summary` | - | - |
| `category` | - | - |
| `file` | - | - |
| `project` | - | - |
| `title` | - | - |
| `uploaded_at` | - | - |

### `class investor_relation.models.InvestorQuestion`

```python
class InvestorQuestion
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `investor_name` | - | - |
| `question_text` | - | - |
| `submitted_at` | - | - |

### `class investor_relation.models.InvestorResponse`

```python
class InvestorResponse
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `question` | - | - |
| `replied_at` | - | - |
| `responder` | - | - |
| `responder_name` | - | The responder's full name, else username; None without a responder. |
| `response_text` | - | - |

### `class investor_relation.models.Meeting`

```python
class Meeting
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `agenda` | - | - |
| `created_at` | - | - |
| `meeting_link` | - | - |
| `scheduled_at` | - | - |
| `title` | - | - |

### `class investor_relation.models.Vote`

```python
class Vote
```

**Bases:** `models.Model`

One account's vote on one proposal.

`voter` is empty only on rows made from the three integer counters the
tally used to be: who cast those votes was never recorded.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `CHOICES` | - | - |
| `cast_at` | - | - |
| `choice` | - | - |
| `proposal` | - | - |
| `voter` | - | - |

### `class investor_relation.models.VotingProposal`

```python
class VotingProposal
```

**Bases:** `models.Model`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `description` | - | - |
| `end_date` | - | - |
| `objects` | - | - |
| `start_date` | - | - |
| `title` | - | - |

### `class investor_relation.models.VotingProposalQuerySet`

```python
class VotingProposalQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `with_tally` | Annotate `votes_yes`, `votes_no` and `votes_abstain`, counted from `Vote` rows. |

##### `with_tally`

```python
def with_tally()
```

Annotate `votes_yes`, `votes_no` and `votes_abstain`, counted from `Vote` rows.

## `investor_relation.views`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CastVoteView` | Record the signed-in user's vote; the unique constraint on Vote refuses a second one. |
| `RelationsDashboardView` | - |
| `SubmitQuestionView` | - |
| `UploadDocumentView` | - |

### `class investor_relation.views.CastVoteView`

```python
class CastVoteView
```

**Bases:** `View`

Record the signed-in user's vote; the unique constraint on Vote refuses a second one.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `post` | - |

##### `post`

```python
def post(request, pk)
```

### `class investor_relation.views.RelationsDashboardView`

```python
class RelationsDashboardView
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

### `class investor_relation.views.SubmitQuestionView`

```python
class SubmitQuestionView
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

### `class investor_relation.views.UploadDocumentView`

```python
class UploadDocumentView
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
