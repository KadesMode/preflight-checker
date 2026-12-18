# preflight-checker
Zero-backend browser checker for AI, errors and templates. This guide for catching unfilled brackets, merge tags, and placeholders before publishing.
# Empty Brackets [] Preflight Check

A single-file browser preflight checker built for **on the record** and independent editorial workflows. Paste a draft to inspect AI jargon, em dashes and double hyphens, stray compound hyphens, empty brackets or placeholders, and sentence rhythm before publishing.

## What It Checks

- **AI Jargon & Clichés:** Flags overused words and phrases in real time with occurrence counts.
- **Em-Dash & Punctuation Guardrail:** Detects em dashes (`—`), double hyphens (`--`), and compound hyphenated words, with one-click swaps to commas, periods, or spaces.
- **Empty Brackets & Placeholders:** Catches `[]`, `TBD`, and bracketed fill-ins before a draft goes live.
- **Readability / Rhythm Check:** Tracks sentence count, average words per sentence, sentence-length standard deviation, and average words per paragraph.
- **Live Highlighted Preview:** Color-coded inline preview with a toggle to hide highlights and a one-click copy button.

## Setup (GitHub Pages)

1. Save the standalone preflight tool as `index.html` in the root of this repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose your main branch and `/ (root)`, then save.

## Usage & Notes

- Everything runs client-side in the browser with no backend or external database.
- Because the page uses Tailwind CSS via CDN and clipboard APIs, test after deploying to confirm fonts, colors, and copy actions match your browser setup.

## Support & Links

- **Buy Me a Coffee:** [@kadesmode](https://buymeacoffee.com/kadesmode)
- **Imprint / Hub:** KMCreative Sound / Kadesmode
