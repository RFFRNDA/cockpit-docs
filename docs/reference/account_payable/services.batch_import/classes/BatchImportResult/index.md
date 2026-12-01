# BatchImportResult

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.batch_import`
- **Bases:** `TableResult`

```python
class BatchImportResult(errors: list[tuple[int | None, str]] = list(), problems: list[Problem] = list(), recorded: PaymentBatch | None = None, recorded_count: int = 0, draft: PaymentBatch | None = None, drafted: int = 0, tied: int = 0, remainders: int = 0, outcomes: list[Outcome] = list(), run: PaymentNumberImport | None = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [batch](attributes/batch.md) | The proposal the list went to, when it went to one place only: the draft, else the recorded proposal. |
| [draft](attributes/draft.md) | - |
| [drafted](attributes/drafted.md) | - |
| [outcomes](attributes/outcomes.md) | - |
| [problems](attributes/problems.md) | - |
| [recorded](attributes/recorded.md) | - |
| [recorded_count](attributes/recorded_count.md) | - |
| [remainders](attributes/remainders.md) | - |
| [run](attributes/run.md) | - |
| [tied](attributes/tied.md) | - |
| [unplaced](attributes/unplaced.md) | The numbers that were not added, each with its reason; the rest of the list went in. |
