# Day 7 field report: would a handler use it?

## 1. Summary for the COO

**Recommendation: CHANGE.**

The prototype demonstrates a claims workflow that could help handlers identify and process claims more clearly. A simulated senior handler, Sunita, tested the three screens and identified important improvements. The biggest issue was incorrect AI financial verification on C-1204, where the AI reported that the amounts matched when they did not. I updated the prototype to highlight the discrepancy and block approval. The idea is worth testing with two real handlers, but it is not ready for production.

## 2. What we showed

- **Claims list:** Shows ready claims first, prioritising claims that have waited the longest.
- **Claim details:** Displays the claimed amount, hospital bill amount and supporting customer documents.
- **Decision screen:** Shows approval, rejection and send-back actions, with missing-document and supervisor approval restrictions.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| C-1204: "I would not approve this as-is. The bill says Rs 1,30,350, not Rs 1,45,000." | Compare the claimed amount with the actual supporting bill and flag mismatches. | Open C-1204. The system must show the Rs 14,650 difference and block approval until resolved. |
| C-1210: "Leave it incomplete until the repair estimate comes in." | Missing mandatory documents must block approval. | Open C-1210. The Approve button must not appear while the estimate is missing. |
| C-1208: "I would not approve this because of the 2-year waiting period." | Clearly flag waiting-period restrictions and require appropriate review. | Open C-1208. Display the 2-year waiting period and require supervisor review for the Rs 3,40,000 claim. |
| Overall: "The AI has to stop stating amounts match unless it actually reconciles the line items against the bill." | AI financial checks must be verified against actual supporting documents. | Open C-1204 and verify that the system identifies the actual bill amount and flags the discrepancy. |

## 4. One wrong AI answer

On C-1204, the AI stated that the amount on the bill matched the claimed amount of Rs 1,45,000. However, the actual hospital bill showed a net payable amount of Rs 1,30,350. This created a difference of Rs 14,650.

The prototype was updated to display both amounts, highlight the mismatch and block approval until the discrepancy is resolved. The real system must verify the original supporting document instead of blindly trusting the AI-generated answer.

## 5. The outcome statement

Reduce the time to handle a claim with complete documents from 193 minutes to 140 minutes for Meridian's health, motor and travel claims by 31 March 2027, without allowing claims above Rs 1 lakh to bypass supervisor approval.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** The AI initially reported that the C-1204 bill amount matched the claimed amount. I compared its answer with the actual hospital bill and found the Rs 14,650 discrepancy.

- **The change request that worked best, word for word:**

"On the C-1204 claim details screen, improve financial verification.

The claim amount is Rs 1,45,000, but the actual hospital bill shows a net payable amount of Rs 1,30,350.

1. Clearly display both amounts side by side.
2. Show a prominent warning that the amounts differ by Rs 14,650.
3. Never show 'amounts match' unless the actual supporting bill has been checked.
4. If the bill cannot be read or verified, show 'Manual verification required'.
5. Do not allow the claim to be approved until the discrepancy is resolved.

Keep the existing three screens and all other claim data unchanged. Do not add login, database or payment functionality."