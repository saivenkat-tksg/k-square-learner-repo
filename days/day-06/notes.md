
# Day 6 – Meridian Mutual Claims Processing

# Job 1 – Where Does the Time Go, and What Would We Save?

## 1. Environment Setup

### Terminal Commands

```bash
cd ~/fde/days/day-06
source ~/day6env/bin/activate
git pull
```

### Terminal Output

```text
Already up to date.
(day6env) venky9100310831@cloudshell:~/fde/days/day-06$
```

## 2. Initial Claim Log Review

### SQL Query

```sql
SELECT *
FROM log
WHERE claim_id = 'C-1001'
ORDER BY started_at;
```

### Terminal Command

```bash
python3 ask.py queries/1_look.sql
```

### Terminal Output

```text
claim_id  claim_type  amount_inr  step
C-1001    motor       95000       Claim received
C-1001    motor       95000       Data entry
C-1001    motor       95000       Policy check
C-1001    motor       95000       Document check
C-1001    motor       95000       Assessment
C-1001    motor       95000       Supervisor approval
C-1001    motor       95000       Payment instruction
C-1001    motor       95000       Customer letter
```

### Interpretation

The claim log shows the processing sequence, responsible person, and timestamps.

Data entry took 13 minutes, and the waiting time before policy check was 2 minutes.

## 3. Work Time vs Waiting Time

### Terminal Command

```bash
cloudshell edit queries/4_work_vs_wait.sql
python ask.py queries/4_work_vs_wait.sql
```

### SQL Query

```sql
WITH steps AS (
    SELECT
        claim_id, step, started_at, ended_at,
        LAG(ended_at) OVER (
            PARTITION BY claim_id ORDER BY started_at
        ) AS previous_step_ended
    FROM log
),
per_claim AS (
    SELECT
        claim_id,
        SUM(date_diff('minute', started_at, ended_at))
            AS work_minutes,
        SUM(COALESCE(
            date_diff('minute', previous_step_ended, started_at), 0
        )) AS wait_minutes
    FROM steps
    GROUP BY claim_id
    HAVING COUNT(*) FILTER (
        WHERE step = 'Request missing documents'
    ) = 0
)
SELECT
    COUNT(*) AS normal_claims,
    ROUND(AVG(work_minutes)) AS avg_work_minutes,
    ROUND(AVG(wait_minutes)) AS avg_wait_minutes,
    ROUND(AVG(work_minutes + wait_minutes))
        AS avg_total_minutes,
    ROUND(
        100 * AVG(wait_minutes) /
        AVG(work_minutes + wait_minutes)
    ) AS percent_waiting
FROM per_claim;
```

### Terminal Output

```text
normal_claims  avg_work_minutes  avg_wait_minutes
156            77.0              116.0

avg_total_minutes  percent_waiting
193.0              60.0
```

### Interpretation

- Average working time: 77 minutes.
- Average waiting time: 116 minutes.
- Average total time: 193 minutes.
- Waiting accounts for 60% of processing time.

## 4. Comparison of Claim Paths

### Terminal Commands

```bash
cloudshell edit queries/5_exceptions.sql
python ask.py queries/5_exceptions.sql
```

### Terminal Output

```text
path                       claims  avg_total_hours
normal                     144     3.1
missing documents          44      64.5
sent back by supervisor    12      4.4
```

### Interpretation

Missing-document claims take the longest time, averaging 64.5 hours.

This indicates that document collection is a major bottleneck.

## 5. Supervisor Approval Check

### Terminal Command

```bash
python3 ask.py queries/6_supervisor.sql
```

### Terminal Output

```text
claim_size       claims_signed_by_supervisor
above 1 lakh     34
1 lakh or less   166
```

### Interpretation

The procedure requires supervisor approval only for claims above ₹1 lakh.

However, 166 claims of ₹1 lakh or less were supervisor-signed. This needs investigation.

## 6. Work Hours by Processing Step

### Terminal Command

```bash
python3 ask.py queries/7_hours.sql
```

### Terminal Output

```text
step                       done_by     times_done  work_hours
Assessment                 handler     214         65.2
Data entry                 handler     200         56.0
Policy check               handler     200         46.8
Document check             handler     244         31.2
Customer letter            handler     200         29.9
Payment instruction        handler     200         16.8
Supervisor approval        supervisor  200         13.5
Request missing documents  handler     44          4.6
Sent back by supervisor    supervisor  14          0.9
Claim received             system      200         0.0
```

### Interpretation

Assessment consumes the highest employee time (65.2 hours).

Data entry is the second-highest activity (56 hours), making it a potential improvement area.

## 7. Estimated Impact of Process Changes

### Terminal Commands

```bash
cloudshell edit queries/8_to_be.sql
python ask.py queries/8_to_be.sql
```

### Terminal Output

```text
claims  today_avg_minutes  new_avg_minutes  percent_faster
156     193.0              111.0            42.0
```

### Interpretation

The proposed changes are:

1. Remove the Data entry step.
2. Remove unnecessary supervisor approval for claims of ₹1 lakh or less.

Estimated time saved:

```text
193 - 111 = 82 minutes
```

Estimated improvement: 42%.

---

# Job 2 – Build the New Claim Flow

## 1. Objective

Build a Python state machine that controls claim transitions and ensures that claims follow predefined business rules.

## 2. Implementation

File:

```text
flow/flow.py
```

### Important Business Rule

```python
SUPERVISOR_LIMIT_INR = 100000
```

Claims above ₹1 lakh require supervisor approval.

Claims of ₹1 lakh or less do not require supervisor approval.

## 3. Testing the Claim Flow

### Terminal Command

```bash
python3 flow/check_flow.py
```

### Terminal Output

```text
PASS  Received -> Ready for assessment, by code, Rs 50000: expected allowed, got: allowed

PASS  Received -> Documents incomplete, by AI, Rs 50000: expected allowed, got: allowed

PASS  Documents incomplete -> Ready for assessment, by code, Rs 50000: expected allowed, got: allowed

PASS  Ready for assessment -> Approved, by person, Rs 80000: expected allowed, got: allowed

PASS  Ready for assessment -> Approved, by AI, Rs 80000: expected refused, got: AI may not trigger this move

PASS  Ready for assessment -> Approved, by person, Rs 250000: expected refused, got: above Rs 1 lakh: it must go to the supervisor first

PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 250000: expected allowed, got: allowed

PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 60000: expected refused, got: Rs 1 lakh or less: it does not need supervisor approval

PASS  Ready for assessment -> Awaiting supervisor, by code, Rs 100000: expected refused, got: Rs 1 lakh or less: it does not need supervisor approval

PASS  Ready for assessment -> Approved, by person, Rs 100000: expected allowed, got: allowed

PASS  Awaiting supervisor -> Ready for assessment, by person, Rs 250000: expected allowed, got: allowed

PASS  Approved -> Paid, by code, Rs 80000: expected allowed, got: allowed

PASS  Approved -> Paid, by AI, Rs 80000: expected refused, got: AI may not trigger this move

PASS  Received -> Paid, by code, Rs 5000: expected refused, got: this move is not in the flow

14 of 14 tests pass.
```

### Interpretation

All 14 tests passed successfully.

The state machine prevents invalid transitions and ensures that AI cannot approve or pay claims.

---

# Job 3 – Can AI Read Meridian's Claims?

## 1. Objective

Test whether an AI model can read an unstructured insurance claim document and extract information into structured JSON.

## 2. Google AI Studio Setup

Open Google AI Studio – Playground.

### Files Used

```text
ai-test/prompt.txt
ai-test/my-test.md
data/claim-documents/02-motor-signal.txt
```

### Terminal Commands

```bash
cloudshell edit ai-test/prompt.txt
cloudshell edit ai-test/my-test.md
cloudshell edit data/claim-documents/02-motor-signal.txt
```

After editing the files, configure the prompt and input in Google AI Studio and click **Run**.

## 3. AI Model Output

### JSON Output

```json
{
  "claim_type": "motor",
  "incident_date": "2026-11-09",
  "amount_claimed_inr": 38500,
  "amount_on_bill_or_estimate_inr": 38500,
  "documents_missing": [],
  "points_for_the_handler": [
    "Third-party vehicle involved (driver Rohan Kulkarni, vehicle MH12 KX 4410) who reportedly accepted fault; no written admission or contact number for the third party is included, and potential subrogation/recovery may need review.",
    "No police report (FIR) was filed because nobody was hurt, which meets the document requirement, though the account of third-party fault is uncorroborated.",
    "The email states that the claim form, driving licence, RC, and 4 photos are attached, but only the garage estimate text is shown here; those attachments need to be checked (including policy MM-POL-10234 status and vehicle match to MH12 PN 7781)."
  ],
  "one_line_summary": "Motor claim for Rs 38,500 after a third-party car hit Priya Nair's parked Hyundai i20 in Pune on 9 Nov 2026, matching the garage estimate with all required documents listed as attached."
}
```

## 4. Interpretation

The AI successfully extracted:

- Claim type: Motor.
- Incident date: 9 November 2026.
- Amount claimed: ₹38,500.
- Bill or estimate amount: ₹38,500.
- Missing documents: Empty list.
- Claim summary: A third-party car hit a parked Hyundai i20 in Pune.

### Points Requiring Handler Attention

1. Verify the third-party vehicle details.
2. Check the actual claim-form attachments.
3. Verify driving licence and RC.
4. Confirm policy status.
5. Verify the vehicle details.
6. Review possible third-party recovery.

**Important:** AI extraction is not final verification. The handler must check the original documents before making claim decisions.

---

# Final Day 6 Summary

| Job | Activity | Result |
|---|---|---|
| Job 1 | Claims process analysis | Identified waiting time and process improvements |
| Job 2 | Python state machine | 14/14 tests passed |
| Job 3 | AI document reading | Extracted structured claim information |

## Key Learnings

1. SQL can identify processing bottlenecks and calculate working and waiting time.
2. Process improvements can reduce unnecessary manual activities.
3. Python state machines enforce business rules.
4. AI can extract useful information from unstructured claim documents.
5. Human verification is important for financial and approval decisions.

## Final Conclusion

Day 6 demonstrated how SQL, Python state machines, and AI can work together to improve insurance claim processing.

The main objective is to reduce delays, automate repetitive work, maintain business rules, and support employees with AI-assisted document processing.
