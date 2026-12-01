# VotingProposalQuerySet

QuerySet kustom untuk VotingProposal yang menyediakan anotasi rekapitulasi jumlah suara.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.QuerySet`

```python
class VotingProposalQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [with_tally](methods/with_tally.md) | Annotate `votes_yes`, `votes_no` and `votes_abstain`, counted from `Vote` rows. |
