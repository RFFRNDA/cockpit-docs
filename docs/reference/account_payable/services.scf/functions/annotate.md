# annotate

Set `is_scf` on each of `entries`: what `marks` says of its pk, None for an AP it says nothing of. The AP list passes the APs of its page, the approval matrix those of the lines it draws, and its PDF all of them.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.scf`

```python
def annotate(entries)
```

## Remarks

DEBT: the AP details window and the AP panel (`ap_entry_detail.html`, `_ap_entry_facts.html`) draw the numbers of an AP
without passing it through this function, so the mark stands in the list, the proposals and the PDF but not there. Calling
it in the views of those two removes it.
DEBT: the mark is drawn for everyone who reads those pages, with no `rbac.FACILITY` level asked, so a reader who cannot
open the Obligo page sees which AP is on a list. Nobody has said who may see it; the answer removes it.
DEBT: no test holds that the AP list, the matrix and its PDF draw the mark; `test_obligo` reads only the value the list
gets. Not written: it has not been compared with the weakest keeper (`/seleksi-tes` section 7). Writing a test that
renders a proposal with an AP on an Obligo list and reads the mark off the three, and running that comparison, removes
it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entries` | - | - |
