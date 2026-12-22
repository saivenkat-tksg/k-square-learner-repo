# Day 7 field report: would a handler use it?

## 1. Summary for the COO

**Recommendation: CHANGE.**

The prototype demonstrates how claims handling could become faster, but it needs improvements before real use. Testing showed that the Claims Inbox can sort claims by waiting time and the Decision screen can block approval when a required document is missing. However, the AI showed an incorrect bill amount for C-1204. The real version must verify amounts against original documents before it is used by handlers.

## 2. What we showed

- **Claims Inbox:** Shows claims and sorts ready claims by waiting hours, helping handlers identify older waiting work.
- **AI Summary:** Shows claim information and an AI-generated summary for the handler to review.
- **Decision:** Shows the claim decision options and blocks approval when required documents are missing.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "Show me the complete claim that has waited the longest." | Sort complete claims by waiting hours, highest first. | Open Claims Inbox and check that C-1204 appears before C-1209. |
| "The actual bill says ₹1,30,350. Why is AI showing ₹1,45,000?" | Read the original bill and flag differences between the bill and claim amount. | Open C-1204 and compare the AI amount with the original bill. |
| "The repair estimate is missing. I cannot approve this claim." | Block approval when a required document is missing. | Open C-1210 and check that no Approve option is available. |

## 4. One wrong AI answer

For claim C-1204, the AI showed the bill amount as ₹1,45,000. However, the original bill shows a net payable amount of ₹1,30,350. The difference is ₹14,650. The real version must read the original bill, identify the correct payable amount and flag the mismatch for handler review.

## 5. The outcome statement

Reduce average handling time for claims without missing documents from 193 minutes to about 140 minutes for eligible claims by reducing retyping and unnecessary supervisor waiting, without approving claims with missing documents or incorrect amounts.

## 6. How I used the AI coding tool

- **One thing it got wrong or left out, and how I found it:** The AI Summary showed ₹1,45,000 for C-1204 instead of the original bill's net payable amount of ₹1,30,350. I found this by comparing the application with the original claim document.
- **The change request that worked best, word for word:** "Sort ready claims by waiting_hours in descending order, showing the claim with the highest waiting time first. Keep the original claim data unchanged."