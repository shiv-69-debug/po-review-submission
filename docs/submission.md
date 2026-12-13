# Demo, pilot and communication drafts

## Three-minute demo outline

- **0:00–0:30:** Explain the repetitive PO-to-Excel task, why five fields are enough for this pilot, and why processing stays on one machine.
- **0:30–1:35:** Upload a synthetic PO, show the original and editable draft, verify the buyer and final payable total, then approve. Show an unapproved draft does not appear in the register export.
- **1:35–2:25:** Export once and open the CSV in Excel. Show the weekly panel with a measured batch and explain the manual baseline. Report 29.7% less time across the two timed batches, not a production guarantee.
- **2:25–3:00:** Cover the scan fallback, a buyer/supplier error found in testing, and the one-week pilot.

[Narrated browser recording (1:40, MP4)](https://github.com/shiv-69-debug/po-review-submission/releases/download/demo-v2/PO-Review-Live-Demo.mp4). The model wait is shortened in the edit.

## One-week pilot

Start with one operations operator on an office computer and the team's existing Excel process. Establish a short manual baseline, then compare complete timed batches. Review every row before export, track corrections and scan fallbacks, and keep manual entry available. At the end of the week, review time and accuracy with the owner and decide whether to expand. An office-only deployment would need access controls and an agreed retention policy before adding users.

## WhatsApp draft

Hi, I’m Shivmurti. Does your operations team copy purchase order details into Excel? I’ve built a short demo that drafts the row locally and lets a person approve it before export. Would a 10-minute walkthrough using sample documents be useful?

## Email draft

**Subject:** Short demo: purchase orders into reviewable Excel rows

Hi [Name],

If your team spends time entering purchase orders into Excel, I’d like to show you a local tool that drafts five fields and lets an operator verify them against the PDF. Nothing is exported before approval. The pilot would use your existing Excel process and measure review time and corrections alongside entry time.

Would you be open to a 10-minute walkthrough with sample documents?

Shivmurti

## 60-second customer demo script

“If your team already uses Excel, here’s what changes. I upload a sample order and the tool drafts five fields on this computer. On the left is the original; on the right is what would become a row. Here I check the buyer and the amount payable. If anything is wrong, I correct it. Until I approve, nothing goes into the register. Now the approved row is ready for Excel. The weekly panel compares the time recorded in the app with a manual baseline. I’d start with one operator for a week and measure whether the process is faster for your documents.”

## Unhappy-user reply and product change

Draft for the buyer/supplier error observed during testing (check against the assignment's exact complaint before submitting):

“Thanks for flagging that the draft used the supplier as the buyer. The buyer should be the company placing the order. Please compare the two names against the PDF before approving. If this has already been approved, correct the buyer and reapprove the same PDF; the next export will contain the corrected row. I’ve clarified the extraction instructions and retested the affected layout.”

Product change: define buyer as the ordering or paying organization, exclude supplier and delivery recipients, and prefer an explicit ordering statement when an agent appears in the header. For a follow-up release, show the supporting text next to the suggested buyer so the reviewer can verify it faster.
