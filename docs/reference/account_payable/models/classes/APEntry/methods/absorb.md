# absorb

Take everything of `other`, a second AP of this AP's LC/SKBDN document and vendor, into this AP and delete it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def absorb(other)
```

## Remarks

None when done, else why a person has to settle it, with nothing changed (`absorb_refusal`, or the plans of the
two together being more than this AP's amount). The ERP payments, the installments with the proposal lines,
records and ties that point at them, the claims on vendor bills, the projects and the way of paying move
along; this AP keeps its own header, and the amount of one from ERP is read again from its payments. When this
AP was added here, the installments the sync mirrored for the payments give way to the document's own, as`instrument_import._adopt` does. One row of the audit log says what went; no person did it, so its actor is
empty.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `other` | - | - |
