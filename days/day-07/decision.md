# Day 7 – Recommendation to the COO

## 1. Recommendation: CHANGE

Change the prototype before committing to a real implementation. The handler simulation showed that the workflow has potential, but financial verification must be reliable before handlers can trust it.

## 2. What the handler showed

**What worked:**
- The claims list helped identify C-1204 as the first ready claim to inspect.
- The workflow made missing documents and supervisor review requirements visible.

**What must change first:**
- Financial verification must compare the actual supporting bill against the claimed amount. C-1204 exposed a Rs 14,650 discrepancy that the AI initially missed.

## 3. Three checks before spending money

1. **Company priority:** Confirm with the COO whether faster claims handling is among the company's top five priorities.
2. **Supervisor authority:** Confirm whether the COO can approve the proposed supervisor approval rule for claims above Rs 1 lakh.
3. **Real bottleneck:** Review Day 6 findings to confirm whether work time or waiting time is the bigger problem. The proposed improvement primarily reduces handling work time.

## 4. Outcome statement

Reduce the time to handle a claim with complete documents from 193 minutes to 140 minutes for Meridian's health, motor and travel claims by 31 March 2027, without allowing claims above Rs 1 lakh to bypass supervisor approval.

## 5. First real version must do

1. Display the claimed amount and actual bill amount side by side and flag discrepancies.
2. Block approval when mandatory documents are missing.
3. Require supervisor approval for claims above Rs 1 lakh.

## 6. Not built yet

The current application is only a prototype.

- No real AI verification or document reconciliation.
- No login or user authentication.
- No database or persistent storage.
- No connection to real insurance claims.
- No actual payment or Finance integration.
- All claims and customer information are made up.

The prototype demonstrates a possible workflow, not a production-ready claims system.