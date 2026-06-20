# Juaben Branch Elections — Tally App (website)

This folder is a ready-to-publish website for the Juaben Constituency branch-election tally app.

## What's inside
- **index.html** — the landing page. When opened, it **auto-downloads** the app, and also shows a "Download" button and an "Open & Use Online" button as backup.
- **tally.html** — the actual tally app (counts results, picks winners, exports). Works offline.

## Publish it on GitHub Pages (no coding needed)

1. Go to **https://github.com/Prime-HR** and click **New** to create a repository.
2. Name it **`juaben-election-tally`**, choose **Public**, and click **Create repository**.
3. On the new repo page, click **"uploading an existing file"**.
4. Drag **both** `index.html` and `tally.html` from this folder into the page, then click **Commit changes**.
5. Go to **Settings → Pages**.
6. Under **Source**, choose **Deploy from a branch**, set Branch to **`main`** and folder to **`/ (root)`**, then **Save**.
7. Wait about a minute. Your live link will be:

   **https://prime-hr.github.io/juaben-election-tally/**

Open that link — the app downloads automatically, or anyone can click **Open & Use Online**.

## Notes
- The app stores results in the browser of the device used (and can export to Excel/CSV and a JSON backup).
- To update the app later, just upload a newer `tally.html` to the same repo.
