# Purchase orders into Excel

I chose purchase-order entry because the team already works in Excel and the result is easy to check: one row per order. I wanted to see whether drafting that row locally would save time once review and export were included.

## 1. What I built

The app shows the PDF on the left and five editable fields on the right: PO number, buyer, order date, currency and grand total. Ollama drafts from selectable text on the same machine. The operator approves each row and can export the local register as a CSV for Excel. Scans can be previewed and entered manually. Invoices, email ingestion, and direct updates to an existing workbook are outside this pilot.

**Run it:** Install Python and Ollama, start Ollama, then run these commands from the repo:

```console
python -m pip install -r requirements.txt
ollama pull qwen3.5:4b
python -m streamlit run app.py
```

Upload a PDF from [`samples/`](samples/). Without Ollama, the app still supports basic label-based prefill and manual entry. The initial model download needs an internet connection; drafting sends PDF text only to the local Ollama endpoint. The SQLite database is created locally and excluded from Git.

## 2. Time saved and how I would introduce it

I timed two batches totaling seven made-up POs. Manual entry took **7:40.13**, and the full app workflow took **5:23.44**. That is **2:16.69 saved (29.7%)** on these batches. The first run was slower on my laptop; I kept the measured times rather than subtracting warm-up. See the [batch breakdown and accuracy notes](docs/maintenance.md).

I would start with one operator for one week. Keep the existing Excel process, time complete batches, and track corrections and cases that need manual entry. At the end of the week, compare the results with a manual benchmark from the team before expanding.

## 3. Day-two request

I checked `PO-D2-731` in a browser: it was missing from the CSV before I approved the row and present in a new CSV afterward. The app stores the approved values separately from draft edits. Reapproving the same PDF updates its saved row. The weekly panel shows the estimated hours saved on timed batches from Monday to Sunday (IST). The first logged batch showed **55.84 seconds (0.0155 hours)** saved. [Maintenance notes](docs/maintenance.md) explain the calculation, checks, owner questions, and why there is no pre-change Git commit.

## 4. Demo

**[Watch or download the narrated app demo (1:40, MP4)](https://github.com/shiv-69-debug/po-review-submission/releases/download/demo-v2/PO-Review-Live-Demo.mp4).** The recording shows the real browser workflow, including local drafting, the CSV before and after approval, and a timed batch entered in the weekly panel. The CSV is previewed in the browser and opens in Excel. See the [demo timestamps](docs/submission.md#demo-timestamps) and the [60-second script](docs/submission.md#60-second-customer-demo-script).

## 5. Reaching users

The [Bengaluru research list](docs/bengaluru-leads.md) covers 10 real businesses, why the workflow might fit, likely decision-maker roles, and public contact routes. The workflow fit is an inference from public information. The [WhatsApp and email messages](docs/submission.md) are drafts. No business or person was contacted.

## 6. Talking to users

The [support reply and product change](docs/submission.md) currently address an observed mistake: the draft put the supplier in the buyer field. I corrected the extraction instructions and retested that PO. The reply is provisional until checked against the exact unhappy-user scenario in the assignment email.

## 7. AI log

The [AI log](docs/ai-log.md) lists the tools used, examples of the requests, what went wrong, and what I decided and tested myself.
