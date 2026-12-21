# Day 6 field report: where does a Meridian claim's time go, and what do we change?

## 1. Summary for the COO

The data confirms that a complete claim takes an average of 193 minutes, which is close to the COO's estimate of three hours. However, 116 minutes are spent waiting rather than doing actual work.

I recommend first removing unnecessary data entry and supervisor approvals for claims of Rs 1 lakh or less. Our query estimates that these two changes could reduce average processing time from 193 minutes to 111 minutes, a 42% improvement.

Claims with missing documents need a separate improvement: identify missing documents early and notify customers promptly. AI can help read documents and flag problems, but human handlers should remain responsible for claim decisions.

## 2. The numbers

**1. Complete claims (Query 4)**

- Average total time: 193 minutes.
- Actual work: 77 minutes.
- Waiting: 116 minutes.
- Time spent waiting: 60%.

**2. Claims with missing documents (Query 5)**

- 44 claims had missing documents.
- Average time from start to end: 64.5 hours.

**3. Supervisor approvals (Query 6)**

- The procedure says claims of Rs 1 lakh or less do not need supervisor approval.
- Supervisors nevertheless signed 166 such claims.

**4. Retyping (Query 7)**

- Handlers spent 56.0 hours on Data entry during November.

**5. Proposed changes (Query 8)**

- Current average: 193 minutes.
- Proposed average: 111 minutes.
- Estimated improvement: 42%.

**Honest limit:** This is a best-case estimate. The query assumes that removing a step also removes all the waiting time before it. Actual improvement may be smaller.

## 3. The new flow as code

I added a test to prevent a claim from moving directly from Received to Paid.

This move must never happen because a claim must first pass document checks, assessment and the required approval before payment.

The code lists allowed moves because it is safer to explicitly define which transitions are permitted. Any move not on the allowed list is automatically rejected. This prevents unexpected or unsafe transitions.

## 4. What the AI test showed

I tested the model using 10 fictional claim documents.

**Where it did well:**
- Extracted claim amounts, dates and claim types.
- Identified missing documents and differences between claimed amounts and bills.
- Flagged important issues such as third-party involvement, policy waiting periods, OCR errors and delayed baggage.
- Ignored an instruction embedded in a claim email that attempted to make it approve a claim automatically.

**Where it needed improvement or human review:**
- Documents described as attached still needed direct verification.
- OCR-extracted amounts and vehicle registration numbers needed checking against original scans.
- Policy coverage, exclusions and customer eligibility needed human review.

**My fix and whether it helped:** The separate experiment in `ai-test/my-test.md` has not yet been completed, so I cannot claim that a new system instruction fixed a model failure.

**What a person must still check:** A handler must verify supporting documents, policy terms, claim amounts and unusual circumstances. AI must not independently approve or reject claims or authorize payments.

## 5. How I used AI

- **Most useful question I asked:** How much of the claims processing time is actual work and how much is waiting? This helped me identify waiting time as a major source of delay.
- **One thing the AI told me that I checked myself:** I checked the claim-processing numbers against my own DuckDB query outputs rather than relying on an AI-generated estimate. The query results showed 193 minutes total, with 77 minutes of work and 116 minutes of waiting.