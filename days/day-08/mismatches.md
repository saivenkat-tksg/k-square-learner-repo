# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

Guide says (line 45): "amount: the premium received, in rupees (for example 14800)."
I saw: the file has 1845000 for MM-POL-23310 (Rs 18,450) and 125000 for MM-POL-40112 (Rs 1,250). The amounts are in paise, not rupees.
What would go wrong: premiums would look 100 times bigger than they are.
Proof: grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv

## Mismatch 2:policy start date
Guide says (line 24): "the two systems always show the same start date."
I saw: for C-1208, CustomerHub says 2021-10-01 but PolicyMaster says 01/10/2026.
I trust: PolicyMaster, because the guide says it is the trusted source for policies.
What would go wrong: using CustomerHub, a handler would approve the claim and Meridian could wrongly pay Rs 3,40,000.
Proof: python3 pull_claim.py C-1208

## Mismatch 3:call limit
Guide says (line 33): "60 calls per minute for all users together."
I saw: only 9 calls were answered, then calls 10 to 15 were refused (429). Same result in two runs.
What would go wrong: on a busy Monday, policy checks would fail and branch offices could be blocked.
Proof: python3 check_limit.py
