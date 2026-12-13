# Day-two maintenance notes

## What changed

The owner asked for human approval before extracted values reach the sheet, and a weekly count of hours saved. The app keeps suggestions editable on screen; only explicit approval writes the reviewed row, source PDF and UTC approval timestamp to SQLite. CSV reads only from the approved register. Editing an approved draft leaves the old approved snapshot in the export until reapproval. Identical PDF bytes update the same row; a revised PDF with different bytes is considered a separate document.

The weekly panel groups operator-logged batch timings by Monday–Sunday IST. It subtracts recorded app time from 75.1933 seconds per approved PO (the first batch's manual average) and converts to hours. No timed batches means “Not measured yet”; negative savings are shown when applicable.

## Benchmark and verification

| Date | Synthetic POs | Manual | Full app | Measured savings |
|---|---:|---:|---:|---:|
| Dec 12 | 3 | 3:45.58 | 2:49.74 | 55.84 s (24.8%) |
| Dec 13 | 4 | 3:54.55 | 2:33.70 | 80.85 s (34.5%) |
| Combined | 7 | 7:40.13 | 5:23.44 | 136.69 s (29.7%) |

One person timed each workflow on the same documents. Totals include the slower first run and use unadjusted stopwatch readings. The second app screenshot has three lap markers; its four-PO total was confirmed by the operator. These are pilot measurements, not a production forecast. The panel uses an estimated manual baseline, so a two-batch panel total is not the same as comparing both measured manual times directly.

The Dec 12 panel was visually verified: 3 timed POs and 0.0155 hours saved. A separate AI-only draft run on three files returned 15/15 fields in 102.61 seconds after a prompt refinement. On four additional PDFs the initial drafts scored 19/20; the model used the supplier as buyer on the revised supply release. After clarifying the buyer instruction, the operator retested that PDF and confirmed the buyer was correct. The other three were not confirmed retested after this change. Manual accuracy was provisionally 11/15 from a clipped screenshot; final approved CSV accuracy was not independently scored.

## Version history and owner questions

Automated checks against a temporary database exercised the Streamlit timing form, the 0.0155-hour calculation, week isolation, and approval storage including a same-PDF update without duplication.

**Browser approval check — passed (Dec 13, 2026).** I uploaded the fictional `PO-D2-731.pdf` and downloaded the register before approving. `PO-D2-731` was absent from the CSV. I clicked **Approve row** and downloaded the register again. `PO-D2-731` was present in the new CSV.

Git was initialized after the day-two work. The initial commit records the actual working state; there is no historical pre-change commit. The early one-row workflow and the later persistent approval gate and weekly report are described here rather than reconstructed as commit history.

Before the pilot, confirm the reporting week and representative manual benchmark, who approves rows, whether changed PDF revisions replace earlier orders, and how long source PDFs should be retained. Confirm whether export snapshots fit the team's current Excel process.
