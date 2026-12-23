# Day 8 field report: Meridian's systems

## 1. Summary for the COO

The investigation tested four systems used by Meridian's claims team: ClaimDesk, CustomerHub, PolicyMaster, and Finance.

All four systems responded during the initial readiness check (`scripts/day-08-ready.sh`).

However, testing revealed three differences between the IT guide and actual system behaviour.

Finance stores premium amounts in paise rather than rupees, policy start dates do not always match between systems, and PolicyMaster has a lower request limit than documented.

**The main recommendation is to verify these issues with IT before building the integration.** Incorrect information could lead to wrong claim decisions or delays in processing.

## 2. The four systems, in one line each

- **ClaimDesk:** Stores insurance claims and their current status; it is the trusted source for claim information. (Source: `python3 pull_claim.py C-1204`; IT guide.)
- **CustomerHub:** Stores customer information and contact details; it provides customer phone numbers and other contact information. (Source: IT guide and `python3 pull_claim.py C-1208`.)
- **PolicyMaster:** Stores policy details, covered members, sum insured, and waiting periods; it is the trusted source for policy information. (Source: `python3 pull_claim.py C-1208`; IT guide.)
- **Finance:** Provides premium payment information through a CSV file (a spreadsheet-style text file) delivered nightly at 2 AM. It is the trusted source for premiums received. (Source: Finance CSV and IT guide.)

## 3. The three mismatches, and why they matter for claims

**Mismatch 1 – Finance amount format**

- The IT guide says Finance amounts are stored in rupees.
- The Finance CSV contained `1845000` for policy `MM-POL-23310`, while the actual premium was Rs 18,450.
- This means the amount is stored in paise and must be divided by 100 to get the rupee value.
- **Why it matters:** Treating paise as rupees could show an amount 100 times higher than the actual premium and lead to incorrect payment checks.
- **Evidence:** `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`.

**Mismatch 2 – Policy start dates**

- The IT guide says CustomerHub and PolicyMaster always show the same policy start date.
- For claim C-1208, CustomerHub showed `2021-10-01`, while PolicyMaster showed `01/10/2026`.
- **Why it matters:** C-1208 involves a Rs 3,40,000 knee replacement claim with a 24-month joint replacement waiting period. Using the wrong date could lead to an incorrect approval or rejection.
- **Evidence:** `python3 pull_claim.py C-1208`.

**Mismatch 3 – PolicyMaster request limit**

- The IT guide says PolicyMaster allows 60 requests per minute.
- In two tests, 10 requests were answered and the next 5 were refused with error 429, meaning too many requests.
- **Why it matters:** Claims handlers and branch offices share this system. Requests being refused could delay policy checks and claims processing.
- **Evidence:** Two runs of `python3 check_limit.py`, with a one-minute wait between tests.

## 4. Trusted sources

PolicyMaster should be trusted for the policy start date because it is the authoritative system for policy information, including coverage and waiting periods. CustomerHub contains a copied policy date, which may be outdated.

For C-1208, PolicyMaster showed a start date of 1 October 2026 and a joint replacement waiting period of 24 months. As of 23 December 2026, that waiting period has not been completed.

If we had relied on CustomerHub's date of 1 October 2021, we could incorrectly conclude that the waiting period had already passed. This could result in an incorrect claim decision.

The correct approach is to use PolicyMaster's date and request confirmation from Underwriting before making a final decision.

**Evidence:** `python3 pull_claim.py C-1208`.

## 5. What we still need from IT

Before building the integration, we need confirmation on the following:

1. **Finance:** Confirm that premium amounts are stored in paise and update the IT guide accordingly.
2. **Policy dates:** Confirm that PolicyMaster is the authoritative source for policy start dates and investigate why CustomerHub showed a different date for C-1208.
3. **Rate limit:** Confirm PolicyMaster's actual request limit and provide an approved request quota for integrations.
4. **Documentation:** Review and update the March 2022 IT guide so it reflects the current behaviour of all four systems.

Once these points are confirmed, we can build the integration with the correct data sources, payment calculations, and request limits.