# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

Hi Farhan,

Thank you for the IT guide. I've been mapping the claims workflow and testing the connections to the four systems.

I noticed three differences between the guide and the actual behaviour:

1. **Finance:** The guide says amounts are stored in rupees, but the CSV contains `1845000` for a premium of Rs 18,450. Could you confirm that the amount is stored in paise?
2. **Policy dates:** CustomerHub showed `2021-10-01`, while PolicyMaster showed `01/10/2026` for C-1208. Could you confirm that PolicyMaster is the authoritative source for policy start dates?
3. **PolicyMaster rate limit:** The guide mentions 60 requests per minute, but my two tests each showed 10 successful calls followed by 5 refusals (429). Could you confirm the current rate limit and the approved quota for integrations?

I understand that system behaviour and documentation can change over time. Your guidance would help us make sure the integration handles these cases correctly.

Thanks for your help!

Regards,  
Saathvik