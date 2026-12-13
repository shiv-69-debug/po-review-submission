# AI log

I used **OpenCode** for development help and **Ollama with `qwen3.5:4b`** for local drafting in the app. OpenCode generated and edited code for the upload and review screens, PDF preview, model integration, approval register, CSV export and weekly panel. It also helped prepare test PDFs and draft the notes. I have not verified the plan used for development AI access.

## Requests I made

- Use my screen recording as the reference for the upload page, then make the review page match it.
- Store the reviewed fields and original PDF only on approval. Keep drafts out of the CSV and update the same row when the same PDF is approved again.
- Draft the five values from PDF text using the model already installed on my laptop. Leave unclear fields blank for review.
- Show estimated weekly hours saved using the stopwatch results and a manual benchmark.

## What went wrong

On an indirect-layout PO the model missed an order reference in a billing sentence. On a revised supply release it chose the supplier instead of the buyer. We clarified the instructions for those fields. The order reference appeared in a later drafting run, and I confirmed the revised supply release returned the correct buyer after its fix. I kept the original four-document result of **19/20** rather than scoring the entire batch again from one retest.

## What I did

I chose the problem, decided to use one register, provided the design reference and gave feedback when the page layout or scrolling was wrong. I ran the app, uploaded the sample POs, checked the drafts against the original PDFs, and tested the buyer fix. I entered and timed both workflows myself on two batches, checked the weekly panel, and verified the CSV before and after approval. I kept the scope to purchase orders and left scanned pages on manual entry for this version.
