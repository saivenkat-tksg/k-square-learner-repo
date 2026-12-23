# Day 8 field report: Meridian's systems

---

## 1. Summary for the COO (4 to 6 lines)

What did you learn about the systems behind the claims team? What is the one thing she should know before we build?

We pulled claims from all four systems behind the claims team, and our program now gives an OK or STOP policy check. The IT guide is wrong in three places. Before we build, the key thing to know is that CustomerHub can show the wrong policy start date. Our check does not yet look at waiting periods, so a handler must still check them.
## 2. The four systems, in one line each

- ClaimDesk: holds claims and their status.
- CustomerHub: holds customer details, such as phone number.
- PolicyMaster: holds policies and what they cover.
- Finance file: a list of premiums received, sent every night.

## 3. The three mismatches, and why they matter for claims

- Premium amount: the guide says rupees, but the file is in paise (1 rupee = 100 paise). Premiums could look 100 times too big. Proof: grep on the finance file.
- Policy start date: the guide says both systems match, but C-1208 has two dates. A claim could be paid wrongly. Proof: pull_claim.py C-1208.
- Call limit: the guide says 60 calls a minute, but only 9 were answered. Checks could fail on a busy day. Proof: check_limit.py.

## 4. Trusted sources

Which system do we trust for the policy start date, and why? What would have happened to claim C-1208?

We trust PolicyMaster for the policy start date, because it holds the policy itself and CustomerHub only keeps a copy. For C-1208, PolicyMaster says 1 October 2026, only 50 days before the surgery, so the 2-year waiting period is not met. Using CustomerHub's 2021 date, the claim of Rs 3,40,000 could have been approved wrongly. Our program still says OK for this claim.

## 5. What we still need from IT

Confirmation that amounts are in paise, the correct source for policy dates, the real call limit, and read-only access to a test copy until 6 January 2027.
