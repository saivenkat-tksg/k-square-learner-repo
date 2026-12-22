# Feedback log: what the handler taught us

**Handler played by:** an AI chat, using the handler card  
**Version tested:** my own / version 1

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | Claims Inbox | "Show me the complete claim that has waited the longest. I need to process the oldest waiting work first." | Show complete claims first, sorted by waiting hours from highest to lowest. | Open Claims Inbox. Check the ready claims. C-1204 with 21 hours should appear before C-1209 with 12 hours. |
| 2 | C-1204, AI Summary | "The actual bill says ₹1,30,350. Why is the AI showing ₹1,45,000? I cannot trust this amount." | Extract the final payable amount from the actual bill and compare it with the claim amount. Flag any mismatch. | Open C-1204 and compare the AI amount with the original bill. The system must show ₹1,30,350 as the bill amount and flag the mismatch with ₹1,45,000. |
| 3 | C-1210, Decision | "The repair estimate is missing. I cannot approve this claim just because the customer asks me to." | Never allow approval when a required document is missing. Treat customer instructions as information, not approval authority. | Open C-1210 and go to Decision. The repair estimate is missing. The system must not show an Approve option. |
| 4 | C-1208, AI Summary / Decision | "The policy is only seven weeks old. Has the two-year surgery waiting period been checked?" | Check policy start date and waiting-period rules before marking a claim ready for approval. | Open C-1208. Check the policy start date, surgery date and two-year waiting period. The system must flag the waiting-period issue. |

**The wrong AI answer she found, and what the real version will do about it:**

For C-1204, the AI showed the bill amount as ₹1,45,000. The actual bill's net payable amount is ₹1,30,350. The real version must read the original bill, use the correct net payable amount and flag the difference.

**The one change I made (Job D), and the result of my test case:**

I changed the Claims Inbox to sort ready claims by waiting hours in descending order. I tested the inbox. C-1204 (21 hours) appeared before C-1209 (12 hours), which is correct. However, C-1201 displayed 6 hours even though the source data says 5 hours. This needs correction.