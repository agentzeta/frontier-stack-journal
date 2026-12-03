# Frontier Stack Journal
Public editorial archive. Static HTML and Markdown sources in articles/, with searchable catalogue. No server required. GitHub Pages serves main/root when enabled.

## Editorial workflow
Each article is a Markdown file with title, deck, category and date front matter. Run `node scripts/build-journal.mjs` from the root to regenerate index.html, content.json and article HTML. Commit generated output. The site uses no external CMS, database or backend; search and topic filters work locally in the browser.

## Hosting
In GitHub Settings > Pages, select Deploy from a branch, main, /(root), or select GitHub Actions and use the Pages workflow if present.
