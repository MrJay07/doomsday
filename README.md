# BPSC 72nd CCE Prelims — paper-based study & practice app

A single-file, offline web app (`index.html`) built from 13 BPSC question papers (English version).
No build step, no dependencies, no network calls.

## Open it
- Double-click `index.html`, or
- serve the folder: `python -m http.server 8000` and open http://localhost:8000

## Host on Vercel through GitHub
1. Create a GitHub repository and add `index.html` (and this README) at the repository root.
2. In Vercel: **Add New → Project → Import** the repository.
3. Framework preset: **Other**. Leave build command and output directory empty. Deploy.

Every push to the default branch redeploys the site.

## Question papers
The 13 papers from the shared "Paper 2026" Drive folder are already embedded in `index.html`
(see **Papers** inside the app for per-paper extraction and answer-checking status).

To add another paper, open **Papers → Load more question papers → Import paper JSON**.
The expected JSON shape is shown on that page. Imported papers are stored in the browser
(localStorage) on that device only.

## Data kept in the browser
Progress, bookmarks, test history and settings are saved in localStorage. Use
**Papers → Back up progress / Restore progress** to move them between devices.

## PDF export
Each of Notes, Mnemonics, Practice sets, Revision list, Atlas and Test results has an
**Export PDF** button. It opens the browser print dialog with a print-friendly layout —
choose "Save as PDF".
