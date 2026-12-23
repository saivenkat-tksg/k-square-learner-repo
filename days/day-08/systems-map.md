# Meridian's systems map

Fill in one block for each system. Use your own words. Write only what you saw yourself, or what the IT guide says and you checked.

**The connection ladder (best first):**

1. **Official API:** the system answers programs on purpose. It is the owner's promise.
2. **Database copy:** read-only, from a copy of the database, never the live one.
3. **File drop:** the system puts a file in a folder on a schedule.
4. **Screen automation:** a robot clicks the screens like a person. Only if nothing else exists.

**Exit plan:** if this connection stops working, or the system changes, what do we do?

---

## ClaimDesk

- **What it holds:** claims: id, customer, policy number, type, amount, incident date, date received, status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations.
- **How we connect (ladder step and how):** step 1, official API (JSON), GET /claims/{claim_id}.
- **How fresh is the data:** live, but handlers update the status by hand.
- **Does the IT guide match what you saw?** Yes, for the claims I pulled.
- **Exit plan:** if the API stops, handlers check claims on the ClaimDesk screen while IT fixes it.

## CustomerHub

- **What it holds:** customers: id, name, city, phone, date joined, their policies.
- **Trusted source for:** customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** step 1, official API (JSON), GET /customers/{customer_id}.
- **How fresh is the data:** live for contact details; the copied policy_start can be wrong.
- **Does the IT guide match what you saw?** No. For C-1208 its policy_start differs from PolicyMaster.
- **Exit plan:** use it only for contact details; take policy dates from PolicyMaster.

## PolicyMaster

-- **What it holds:** policies: holder, product, status, start date, sum insured, members, waiting periods.
- **Trusted source for:** policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer.
- **How we connect (ladder step and how):** step 1, old web service (XML), GET /policy?no={policy_no}. Read only.
- **How fresh is the data:** live.
- **Does the IT guide match what you saw?** No. The guide says 60 calls per minute; only 9 were answered.
- **Exit plan:** if it refuses or stops, wait and retry, and check urgent policies by hand. Only Raghav knows it well, so note what we learn.

## Finance file (from FinPay)

- **What it holds:** this year's premiums, one row per payment.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** step 3, file drop, a nightly CSV in finance-drop.
- **How fresh is the data:** written at 2 am, complete up to the day before.
- **Does the IT guide match what you saw?** No. The guide says rupees; the file is in paise.
- **Exit plan:** if the file is missing or its format changes, stop the premium check, warn the handler and ask Finance.
---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | Claims are managed there |
| Customer's phone | CustomerHub | Trusted for contact details |
| Policy start date | PolicyMaster | Original record; CustomerHub only holds a copy |
| Premium paid | Finance file (FinPay) | Trusted for money received |