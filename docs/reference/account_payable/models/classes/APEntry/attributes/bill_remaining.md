# bill_remaining

What ERP says is left to pay on the vendor bills this AP claims, or None.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

The sum of their `BillRemaining`. None while the AP claims no bill, or ERP gave no figure for one of
them: the total of the known ones would read as the whole.

DEBT: a claim is never moved (`APEntryLoader._claim_bills`), so an AP whose payments ERP moved to another
bill still shows the old bill's figure and the AP that holds them has none. Moving the claim once its
holder has no live payment of the bill left removes it.
DEBT: a bill whose live payments sit in two or more APs is claimed by none, so those APs keep the "Not paid
yet" line. A rule for which of them shows the bill removes it.
