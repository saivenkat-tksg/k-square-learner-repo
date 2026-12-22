# Decision: commit, change or stop

**1. My recommendation: CHANGE**

Change the prototype before committing money because testing found an incorrect bill amount and a data accuracy issue.

**2. What the handler showed us**

Two things that worked:
- The Claims Inbox sorts claims by waiting hours, putting the longest-waiting ready claim first.
- The Decision screen blocks approval when C-1210 is missing its repair estimate.

One thing that must change first:
- C-1204 shows ₹1,45,000, but the actual bill says ₹1,30,350. The system must extract and verify the correct amount.

**3. Three checks before we spend money**

- Is faster claims handling a top-five company priority? Ask the COO to confirm.
- Can the COO approve the supervisor rule? Confirm with the COO and the relevant claims authority.
- Are we fixing the real bottleneck? Day 6 shows 193 minutes total, with 17 minutes of retyping and about 41 minutes of supervisor waiting that could potentially be reduced.

**4. The outcome statement**

Reduce average handling time for claims without missing documents from 193 minutes to about 140 minutes for eligible claims by introducing automated data entry and reducing unnecessary supervisor waiting, without approving claims with missing documents or incorrect amounts.

**5. What the first real version must do**

1. Read the actual bill and verify the amount against the claim amount.
2. Block approval when required documents are missing.
3. Check policy waiting periods before marking a claim ready for approval.

**6. What is not built yet**

The prototype only demonstrates the screens and sample claim data. It does not yet reliably read original documents, connect to live claim records, verify every policy rule, send real customer messages, or obtain an actual supervisor's approval. These capabilities must be built and tested before production use.