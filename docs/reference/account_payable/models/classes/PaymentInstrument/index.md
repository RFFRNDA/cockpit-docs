# PaymentInstrument

TT, LC, SKBDN, ... The list is still growing, so a lookup table rather than choices. Rows are created on first use (`named`), never by migration.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentInstrument
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [LC_SKBDN](attributes/LC_SKBDN.md) | - |
| [name](attributes/name.md) | - |
| [TT](attributes/TT.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [canonical](methods/canonical.md) | The one spelling of an instrument's name: punctuation dropped, words spaced once, upper case (`L/C` is `LC`). |
| [named](methods/named.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |
