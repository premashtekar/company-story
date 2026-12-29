# A company's story

Turns a company's filings (JSON) into a page a business owner can read quickly: what happened each year, how revenue and profit changed, and what looks wrong in the data.

The example company and all its figures are made up.

## Run it
Open `index.html` in a browser. There is no build step. Fonts load from Google Fonts, with fallbacks.

## How it works
1. `analyse()` reads the filings, converts amounts to rupees and records problems.
2. `render()` builds the headline, charts, timeline and problem cards.
3. You can load another JSON file; it is read in your browser and not uploaded.

## Judgement calls
- Duplicate filings are counted once.
- Where accounts were filed twice for a year, the latest is used.
- A "lakhs" figure far below both neighbouring years is read as crores, and marked as an assumption.
- Missing years are shown as gaps, not estimated.
- A loan repayment dated before its registration is flagged, not corrected.

## AI use
Built with AI. Chats are in `ai-chats/`.
