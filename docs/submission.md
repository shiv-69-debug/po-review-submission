# Demo, pilot and communication drafts

## Demo timestamps

- **0:00:** Upload a synthetic PO and start the local AI draft.
- **0:16:** Check the buyer and payable amount against the PDF; show that the draft is absent from the CSV.
- **0:35:** Approve the row and preview the fresh CSV in the browser.
- **0:50:** Log a timed batch, explain the manual baseline, and report the measured 29.7% time reduction across two batches.
- **1:19:** Explain the scan fallback, the buyer/supplier error, and the one-week pilot.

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

> I tried your app yesterday. It's confusing and I don't have time for another app. Why should I use this?

“If this adds work to your day, there’s no reason to switch. You’d keep using Excel. The app is meant to save the typing: it drafts five fields from the PDF, you check them, and you download an approved row for Excel. Where did you get stuck yesterday? If you’re open to it, we can try one sample PO together and time the whole process, including getting the row into Excel. If it’s still slower than what you do now, stick with your current process.”

**What I’d change:** Give the operator one clear next action at each step: upload a PO, check and approve the row, then download it for Excel. After approval, put the download button next to the confirmation. Keep batch timing below the main workflow so the owner can still see the weekly report. I’d test the revised flow with a first-time operator and measure whether they can get an approved row into Excel without help, and how long it takes compared with manual entry.
