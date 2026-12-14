# AI log

**Development:** I used **OpenAI GPT 6.2 Sol (`gpt-6.2-sol`) through OpenCode**, on a paid plan with the reasoning setting set to **Low**. It helped me build and revise the upload and review screens, PDF preview, model integration, approval register, CSV export, and weekly report. It also helped prepare sample PDFs and draft project notes.

**In the app:** I used **Qwen 3.5 4B (`qwen3.5:4b`) through Ollama**. It runs locally and drafts five fields from selectable PDF text: PO number, buyer, order date, currency, and grand total. A person must review and approve the row before it enters the register.

## Requests I made

- I chose the purchase-order workflow, guided the design, ran the tests, and timed both manual entry and the full app workflow myself. I asked for help implementing that workflow and making the review and approval steps clear.
- “Store the reviewed fields and original PDF only on approval. Keep drafts out of the CSV and update the same row when the same PDF is approved again.”
- “Draft the five values from PDF text using the model already installed on my laptop. Leave unclear fields blank for review.”
- “Show estimated weekly hours saved using the stopwatch results and a manual benchmark.”
- “Make the weekly report visible below the register, and fix the landing page so I can scroll back to the top.”
- “Clarify the extraction guidance so an indirect order reference is found and the buyer is not confused with the supplier.”

## What went wrong

On an indirect-layout PO the local drafting model missed an order reference in a billing sentence. On a revised supply release it chose the supplier instead of the buyer. We clarified the extraction instructions for those fields. The order reference appeared in a later drafting run, and I confirmed the revised supply release returned the correct buyer after its fix. I kept the original four-document result of **19/20** rather than scoring the entire batch again from one retest.

During UI work, an early weekly report was hidden behind a sidebar control and the landing layout made it difficult to scroll back to the top. I reported these issues; the report was moved below the register and the landing page was changed to normal vertical flow. The scroll fix was syntax-checked, but no browser retest is documented. A short pixel-style reveal was also implemented, but exact animation parity with the reference was not browser-verified.

## What I did

I chose the purchase-order problem and one-register workflow, provided the design reference, and gave feedback on layout, scrolling, and extraction errors. I ran the app, uploaded sample POs, checked drafts against the source PDFs, and confirmed the buyer correction. I entered and timed both workflows myself on two batches, checked the weekly panel, and verified the CSV before and after approval. I set the scope to purchase orders and kept scanned pages on manual entry for this version. The timing and verification details are recorded in [maintenance notes](maintenance.md).
