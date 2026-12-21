

# Day 06 - Field Notes
## Meridian Mutual - Insurance Claims Process

## Job A - Claims Analysis

We analysed the insurance claim log using SQL and Python.

Key findings:

- Assessment average work time: 18 minutes.
- Data entry average work time: 17 minutes.
- Policy check average work time: 14 minutes.
- Supervisor approval average work time: 4 minutes.
- Normal claims averaged 77 minutes of work and 116 minutes of waiting.
- Waiting represented 60% of total time for those normal claims.
- Missing-document claims averaged 64.5 hours.
- Claims sent back by supervisors averaged 4.4 hours.
- 166 claims of Rs 1 lakh or less appeared in supervisor activity records.

Conclusion:
Waiting and missing documents increase claim processing time.

## Job B - Procedure vs Actual Process

The written procedure has six main steps:

1. Claim received.
2. Policy check.
3. Document check.
4. Assessment.
5. Supervisor approval when the amount is above Rs 1 lakh.
6. Payment and customer letter.

Differences found:

- Data entry appears in the actual log but is not separately listed in the procedure.
- Request missing documents appears 44 times.
- Sent back by supervisor appears 14 times.
- Supervisor activity also includes claims of Rs 1 lakh or less.

Conclusion:
The actual process has extra steps and rework that are not clearly shown in the written procedure.

## Job C - The Sort

We classified claim activities as code, AI, person or delete.

- Data entry: Code.
- Policy check: Code.
- Document check: Code.
- Request missing documents: Code.
- Reading documents: AI.
- Deciding claim amount: Person.
- Unnecessary supervisor approval for claims up to Rs 1 lakh: Delete.
- Supervisor approval above Rs 1 lakh: Person.
- Payment instruction: Code.
- Customer letter: Code.

Conclusion:
Remove unnecessary work before automating. Humans must make important claim decisions.

## Job D - State Machine

A state machine shows how a claim moves from one status to another.

Claim states:

Received -> Documents incomplete -> Ready for assessment -> Awaiting supervisor -> Approved -> Paid.

Rejected is another possible state.

Triggers:

- Code checks whether required documents are available.
- A person makes claim decisions and supervisor approvals.
- Code updates payment status after Finance confirms payment.

Forbidden move:

Received -> Paid must never happen.

Reason:
A claim must go through document checks, assessment and approval before payment.

AI must never independently trigger payment.

Food delivery example:

Order placed -> Restaurant accepted -> Preparing -> Out for delivery -> Delivered.

## Job E - Testing AI on Claim Documents

Purpose:
Test whether AI can read claim documents and prepare a useful summary.

Safety:
Only fictional claim documents should be pasted into a free AI tool. Never paste real customer information.

Test 01 - Motor claim:

- Claim type: Motor.
- Incident date: 2026-11-09.
- Amount claimed: Rs 38,500.
- Estimate amount: Rs 38,500.
- AI reported no missing documents.
- AI highlighted possible third-party recovery.
- AI asked for human verification of the attachments.

Observation:
AI produced a useful summary but a person must verify the actual attachments.


Conclusion:
AI can help read and summarise documents, but a person must check missing documents, dates, amounts and unusual information. AI must never approve or reject a claim.

## Overall Conclusion

Code is useful for fixed rules and repetitive tasks. AI can help read documents. People must remain responsible for claim decisions and approvals.

The claim process should be faster, but it must remain safe and accurate.

