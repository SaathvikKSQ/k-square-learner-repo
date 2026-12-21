# The new claim flow, as a state machine

A **state** is where a claim is right now. A **move** takes a claim from one state to the next.

## States

Received, Documents incomplete, Ready for assessment, Awaiting supervisor, Approved, Rejected, Paid

## Moves

| From | To | When | Triggered by |
|---|---|---|---|
| Received | Documents incomplete | A required document is missing | Code |
| Received | Ready for assessment | All required documents are present | Code |
| Documents incomplete | Ready for assessment | The customer sends the missing document and completeness is confirmed | Code |
| Ready for assessment | Approved | Amount up to Rs 1 lakh and handler agrees | Person |
| Ready for assessment | Awaiting supervisor | Amount above Rs 1 lakh | Code |
| Awaiting supervisor | Approved | Supervisor agrees | Person |
| Awaiting supervisor | Ready for assessment | Supervisor sends it back | Person |
| Ready for assessment | Rejected | Handler determines that the claim is not covered by the policy | Person |
| Approved | Paid | Finance confirms payment | Person |

## One move that must never happen

**Received → Paid**

This must never happen because every claim must pass document checks, assessment and the required approval process before payment. Direct payment could result in unauthorized payments.

**AI safety rule:** AI can assist with reading documents and identifying issues, but it cannot independently approve, reject or authorize payment for a claim.