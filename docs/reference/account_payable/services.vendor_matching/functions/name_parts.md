# name_parts

``(words, forms)`` of a vendor's name: the words that name it, lower case with no punctuation, and the legal forms it wrote (`_FORMS`, `_ENDING_FORMS` last), which are no part of the name itself.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.vendor_matching`

```python
def name_parts(name: str | None) -> tuple[str, frozenset[str]]
```

## Remarks

"PT. Maju Jaya" and "Maju  Jaya, PT" give the same words; "PT Maju" and "CV Maju" give the same words and two
forms, since two companies may carry one name under two forms.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `name` | `str \| None` | - |
