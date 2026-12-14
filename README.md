# Purchase orders into Excel

I chose purchase-order entry because the team already works in Excel and the result is easy to check: one row per order. I wanted to see whether drafting that row locally would save time once review and export were included.

## 1. README: Option D — purchase-order entry

The app shows the PDF on the left and five editable fields on the right: PO number, buyer, order date, currency and grand total. Ollama drafts from selectable text on the same machine. The operator approves each row and can export the local register as a CSV for Excel. Scans can be previewed and entered manually. Invoices, email ingestion, and direct updates to an existing workbook are outside this pilot.

**[Open the live Streamlit app](https://8tgyvztxjpabhjya9syegb.streamlit.app/).** Try a fictional PDF from [`samples/`](samples/). The hosted app supports PDF preview, basic label-based prefill, manual edits, approval, CSV export, and weekly reporting. Its demo register is shared; use only sample data. The Ollama drafting button requires the local setup below.

**Videos:** [Three-minute narrated demo](https://github.com/shiv-69-debug/po-review-submission/releases/download/demo-v1/PO-Review-Demo.mp4) · [Real browser walkthrough with Ollama (1:40)](https://github.com/shiv-69-debug/po-review-submission/releases/download/demo-v2/PO-Review-Live-Demo.mp4) · [Walkthrough timestamps](docs/submission.md#demo-timestamps).

**Run it:** Install Python, then run this from the repo:

```console
python -m pip install -r requirements.txt && python -m streamlit run app.py
```

Upload a PDF from [`samples/`](samples/). Basic label-based prefill and manual entry work immediately. To enable AI drafting, install and start Ollama, then run `ollama pull qwen3.5:4b`. The initial model download needs an internet connection; drafting sends PDF text only to the local Ollama endpoint. The SQLite database is created locally and excluded from Git.

## 2. The problem and my solution

At a 50-person export company, operations staff copy information from incoming documents into Excel. This pilot focuses on purchase orders: staff upload a PDF, check five suggested values against the source, and approve a row for CSV export into their existing Excel workflow.

I timed two batches totaling seven made-up POs. Manual entry took **7:40.13**, and the full app workflow took **5:23.44**. That is **2:16.69 saved (29.7%)** on these batches. The first run was slower on my laptop; I kept the measured times rather than subtracting warm-up. See the [batch breakdown and accuracy notes](docs/maintenance.md).

I would start with one operator for one week. Keep the existing Excel process, time complete batches, and track corrections and cases that need manual entry. At the end of the week, compare the results with a manual benchmark from the team before expanding.

## 3. Working first version

Try the free hosted app in section 1, or use the command there to run the same Streamlit app locally. The [recorded walkthrough](docs/submission.md#demo-timestamps) shows the local AI-assisted workflow from upload to export.

## 4. Maintenance: day-two request

I checked `PO-D2-731` in a browser: it was missing from the CSV before I approved the row and present in a new CSV afterward. The app stores the approved values separately from draft edits. Reapproving the same PDF updates its saved row. The weekly panel shows the estimated hours saved on timed batches from Monday to Sunday (IST). The first logged batch showed **55.84 seconds (0.0155 hours)** saved. [Maintenance notes](docs/maintenance.md) explain the calculation, checks, owner questions, and why there is no pre-change Git commit.

## 5. Reaching users

The [Bengaluru research list](docs/bengaluru-leads.md) covers 10 real businesses, why the workflow might fit, likely decision-maker roles, and public contact routes. The workflow fit is an inference from public information. See the [WhatsApp and email drafts](docs/submission.md#whatsapp-draft) and the [60-second demo script](docs/submission.md#60-second-customer-demo-script). No business or person was contacted.

## 6. Talking to users

The [support reply and proposed product change](docs/submission.md#unhappy-user-reply-and-product-change) address the user's confusion and concern about adding another app to their Excel workflow.

## 7. AI log

The [AI log](docs/ai-log.md) lists the tools used, examples of the requests, what went wrong, and what I decided and tested myself.
