# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

### Mismatch 1 – Finance amount is in paise, not rupees

**What the guide says:** The Finance CSV `amount` field is stored in rupees.

**What I found:** The CSV contains `1845000` for policy `MM-POL-23310`. The actual premium is Rs 18,450, meaning the amount is stored in paise.

**Evidence / command:**
```bash
grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv
```

**Why it matters:** If the program treats paise as rupees, it reports a premium 100 times larger than the actual amount. This could mislead claims handlers and cause incorrect policy checks.

**Suggested action:** Confirm the correct unit with Finance and update the IT guide and integration logic.

### Mismatch 2 – Policy start dates do not match

**What the guide says:** CustomerHub and PolicyMaster always show the same policy start date.

**What I found:**
- CustomerHub: 2021-10-01
- PolicyMaster: 01/10/2026

**Evidence:** `python3 pull_claim.py C-1208`

**Trusted source:** PolicyMaster, because it is the authoritative system for policy details and coverage.

**Why it matters:** The policy has a 24-month joint replacement waiting period. An incorrect start date could lead to an incorrect approval or rejection of a Rs 3,40,000 claim.

**Suggested action:** Ask IT and Underwriting to confirm the correct start date and investigate why CustomerHub has a different date.

### Mismatch 3 – PolicyMaster rate limit is lower than documented

**What the guide says:** PolicyMaster allows 60 requests per minute.

**What I found:** In two separate tests, only 10 requests were answered. The remaining 5 requests were refused with HTTP 429 (TOO MANY CALLS).

**Evidence:** `python3 check_limit.py` (run twice, with a one-minute wait between tests).

**Why it matters:** Multiple claims handlers and branch offices share PolicyMaster. Requests may be refused, slowing down claims processing.

**Suggested action:** Ask IT to confirm the current rate limit and provide an approved request quota for integrations.