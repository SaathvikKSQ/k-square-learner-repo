# Feedback log: what the handler taught us

**Handler played by:** An AI chat, using the handler card  
**Version tested:** My own

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | C-1204, claim details | "I would not approve C-1204 as-is. The bill says Rs 1,30,350, not Rs 1,45,000." | The system must compare the claimed amount against the actual hospital bill and flag mismatches. It must not report a match without verifying the bill. | Open C-1204. Check the claim amount against the hospital bill. The system must flag the Rs 14,650 difference and prevent approval until it is resolved. |
| 2 | C-1210, decision | "I would not click any Approve button. Leave it incomplete until the repair estimate comes in." | Claims with missing mandatory documents must not have an Approve option. | Open C-1210 and go to the decision screen. The Approve button must not appear while the repair estimate is missing. |
| 3 | C-1208, claim details | "I would not approve C-1208 because of the 2-year waiting period. I'd route it for review." | The system must clearly display policy waiting-period restrictions and flag claims that may not be eligible. Claims above Rs 1 lakh must go to the supervisor. | Open C-1208. The 2-year waiting period must be clearly displayed, and the Rs 3,40,000 claim must require supervisor review. |
| 4 | Overall workflow | "I wouldn't trust this on Monday as-is. The AI has to stop stating 'amount on the bill matches' unless it actually reconciles the line items against the bill itself." | AI-generated financial checks must be verified against the actual supporting documents. Unverified amounts must be marked for manual review, not presented as confirmed. | Open C-1204. Ask the AI to verify the bill. It must identify the actual net payable amount of Rs 1,30,350 and flag the mismatch instead of claiming the amounts match. |

**The wrong AI answer she found, and what the real version will do about it:**

The AI incorrectly stated that the bill amount matched the claim amount of Rs 1,45,000. However, the actual hospital bill showed a net payable amount of Rs 1,30,350. The difference is Rs 14,650. The real system must read and verify the actual bill amount, flag the discrepancy and require manual review before approval.

**The one change I made (Job D), and the result of my test case:**
I updated the C-1204 financial verification screen. It now displays the claimed amount (Rs 1,45,000) and actual hospital bill net payable (Rs 1,30,350) side by side. It highlights the Rs 14,650 difference and blocks approval until the discrepancy is resolved.

**Test result:** The updated screen correctly displays both amounts, identifies the mismatch and shows a clear warning. The prototype now makes the financial discrepancy visible to the handler instead of incorrectly reporting that the amounts match.