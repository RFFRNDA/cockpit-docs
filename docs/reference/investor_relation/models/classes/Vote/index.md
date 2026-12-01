# Vote

One account's vote on one proposal.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class Vote
```

## Remarks

`voter` is empty only on rows made from the three integer counters the
tally used to be: who cast those votes was never recorded.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cast_at](attributes/cast_at.md) | Waktu pemberian suara yang dicatat otomatis. |
| [choice](attributes/choice.md) | Pilihan suara yang diberikan sesuai daftar pada CHOICES. |
| [CHOICES](attributes/CHOICES.md) | Daftar pilihan suara voting yaitu 'yes', 'no', dan 'abstain'. |
| [proposal](attributes/proposal.md) | Relasi ForeignKey ke VotingProposal yang diberi suara. |
| [voter](attributes/voter.md) | Relasi ForeignKey opsional ke akun pemilih dengan batasan unik satu suara per proposal bila voter terisi. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
