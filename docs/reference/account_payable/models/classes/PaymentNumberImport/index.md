# PaymentNumberImport

One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentNumberImport
```

## Remarks

Written once, when the list has been read, whether it went in or not; a list with no number in it is not
written, and neither is a file that could not be read. `refused` is the code of the refusal when nothing was
imported (an empty or too long list, or a clash found under the lock), and then every row says `refused`. Both
models are append-only, as `PaymentBatchEvent` is: what happened to the proposals afterwards is theirs to say, and a
row keeps the number of the proposal it went to even when that proposal was discarded.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [at](attributes/at.md) | - |
| [by](attributes/by.md) | - |
| [FILE](attributes/FILE.md) | - |
| [objects](attributes/objects.md) | - |
| [PASTE](attributes/PASTE.md) | - |
| [refused](attributes/refused.md) | - |
| [source](attributes/source.md) | - |
| [SOURCE_CHOICES](attributes/SOURCE_CHOICES.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
