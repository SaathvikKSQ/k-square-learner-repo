# Decision: what we will solve for Meridian Mutual

1. **The business problem, in one sentence:**

   The claims process takes too long because a significant amount of time is spent waiting rather than performing actual work.

2. **Today (the baseline, from the log):**

   - A claim without missing documents takes **193 minutes** in total, of which **77 minutes** are work and **116 minutes** are waiting.
   - The longest relevant wait is before **Supervisor approval** (about **44 minutes**). Document check is excluded because its average is affected by the missing-documents loop.
   - **44 of 200 claims** went through the missing-documents loop and took about **64.5 hours** each.
   - The supervisor signed **166 claims** of Rs 1 lakh or less, which the procedure says do not need supervisor approval.

3. **The new process (to-be):**

   - Remove unnecessary duplicate steps and coordinate payment instruction and customer letter generation.
   - Use plain code to check document completeness and identify claims above Rs 1 lakh.
   - Use AI to read claim documents, extract information and flag missing or inconsistent details.
   - Keep assessment and rejection decisions with a human handler.
   - Require supervisor approval only for claims above Rs 1 lakh. Keep payment authorization under human control.

4. **How we will know it worked:**

   Measure the average total processing time for claims without missing documents, in minutes. Compare it against the current baseline of **193 minutes** to check whether the new process reduces delays.