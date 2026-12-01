# PaymentNumberImportRow

What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentNumberImportRow
```

## Remarks

`outcome` is `RECORDED` (in the recorded proposal), `DRAFTED` (in the draft), one of `LEFT_OUT` (`SKIPPED`: already
in another proposal; `SAME_INSTALLMENT`: another number of the list pays the same installment; `REPEATED`: the list
holds the number again), `REFUSED` (the whole list was), or the code of the problem that kept it out
(`services.batch_import.MESSAGES`), which with `REFUSED` is what the pages call not added.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [batch](attributes/batch.md) | - |
| [batch_number](attributes/batch_number.md) | - |
| [DRAFTED](attributes/DRAFTED.md) | - |
| [LEFT_OUT](attributes/LEFT_OUT.md) | - |
| [NOT_FOUND](attributes/NOT_FOUND.md) | - |
| [number](attributes/number.md) | - |
| [NUMBER_LENGTH](attributes/NUMBER_LENGTH.md) | - |
| [outcome](attributes/outcome.md) | - |
| [RECORDED](attributes/RECORDED.md) | - |
| [REFUSED](attributes/REFUSED.md) | - |
| [REPEATED](attributes/REPEATED.md) | - |
| [row](attributes/row.md) | - |
| [run](attributes/run.md) | - |
| [SAME_INSTALLMENT](attributes/SAME_INSTALLMENT.md) | - |
| [SKIPPED](attributes/SKIPPED.md) | - |
| [WENT](attributes/WENT.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [added_by_imports_of_kind](methods/added_by_imports_of_kind.md) | The rows that went into a proposal (recorded or drafted) in imports of the kind `by` works in: the one rule of a number "added later", for the history's counts and for the page of an import. |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
