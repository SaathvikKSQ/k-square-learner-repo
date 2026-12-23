# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** ClaimDesk, CustomerHub, and PolicyMaster.
2. **Database copy:** Not used in this exercise.
3. **File drop:** Finance CSV.
4. **Screen automation:** Not currently used.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

-  **What it holds:** Insurance claims and their current status.
- **Trusted source for:** Claim details and claim status.
- **Owner (who says yes to access):** Claims Operations.
- **How we connect (ladder step and how):** Official API returning JSON.
- **How fresh is the data:** Live.
- **Does the IT guide match what you saw?** Handlers update claim statuses manually.
- **Exit plan:** Stop processing, retry safely, and contact the system owner. Do not guess or manually change claim data.

## CustomerHub

- **What it holds:** Customer information and contact details.
- **Trusted source for:**  Customer contact details, such as phone numbers.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Official API returning JSON.
- **How fresh is the data:** Live.
- **Does the IT guide match what you saw?** Policy start dates in CustomerHub are copied from PolicyMaster and may be outdated.
- **Exit plan:** Stop relying on unavailable data, retry safely, and contact the system owner.

## PolicyMaster

- **What it holds:** Insurance policies, coverage details, and waiting periods.
- **Trusted source for:** Policy details, start dates, sum insured, and covered members.
- **Owner (who says yes to access):** Underwriting (Raghav Iyer).
- **How we connect (ladder step and how):** Official API returning XML.
- **How fresh is the data:** Live.
- **Does the IT guide match what you saw?** The API has a rate limit. Our tests showed 10 successful calls followed by 5 refusals (429), despite the guide claiming 60 calls per minute.
- **Exit plan:** Stop policy checks, avoid repeated requests, and contact IT or Underwriting. Do not rely on copied CustomerHub policy data.

## Finance file (from FinPay)

- **What it holds:**  Premium payments received from customers.
- **Trusted source for:** Confirming whether premiums have been received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Nightly CSV file drop.
- **How fresh is the data:** Updated daily at 2 AM; today's payments appear in tomorrow's file.
- **Does the IT guide match what you saw?**The CSV amount is stored in paise, not rupees. Divide by 100 to get the rupee amount.
- **Exit plan:** Check the latest available CSV, confirm its date, and contact Finance if the file is missing or outdated.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | Official source for claim details and status. |
| Customer's phone | CustomerHub | Official source for customer contact details. |
| Policy start date | PolicyMaster | Authoritative source for policy information. |
| Premium paid | Finance CSV | Records premiums received by Finance. |

## Where the guide differs from reality
| System | What the guide says | What we found |
|---|---|---|
| Finance | Amount is stored in rupees. | Amount is stored in paise. |
| CustomerHub / PolicyMaster | Both show the same policy start date. | C-1208 showed different dates. |
| PolicyMaster | 60 requests per minute. | 10 successful calls, followed by 429 refusals. |


## Exit plan

- **ClaimDesk:** Stop processing if unavailable, retry safely, and contact Claims Operations.
- **CustomerHub:** Avoid using incomplete customer details and contact Sales and Service.
- **PolicyMaster:** Stop policy verification if unavailable or rate-limited. Avoid repeated calls and contact Underwriting or IT.
- **Finance:** Check the latest CSV file date. If missing or outdated, confirm payment information with Finance.