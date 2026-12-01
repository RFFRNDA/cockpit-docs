# can_request_disbursement

Its funds can be requested now: verified, no request yet, campaign not cancelled.

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Milestone`

## Remarks

The pages that offer the request and `DisbursementCreateView` both ask
this, so the button never leads to a refusal. Who may press it is the
permission guard of that view, not asked here.
