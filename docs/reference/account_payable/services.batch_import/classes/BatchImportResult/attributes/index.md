# Attributes (BatchImportResult)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [batch](batch.md) | - | The proposal the list went to, when it went to one place only: the draft, else the recorded proposal. |
| [draft](draft.md) | `PaymentBatch \| None` | - |
| [drafted](drafted.md) | `int` | - |
| [outcomes](outcomes.md) | `list[Outcome]` | - |
| [problems](problems.md) | `list[Problem]` | - |
| [recorded](recorded.md) | `PaymentBatch \| None` | - |
| [recorded_count](recorded_count.md) | `int` | - |
| [remainders](remainders.md) | `int` | - |
| [run](run.md) | `PaymentNumberImport \| None` | - |
| [tied](tied.md) | `int` | - |
| [unplaced](unplaced.md) | - | The numbers that were not added, each with its reason; the rest of the list went in. |
