# Shortform

A small, static acronym lookup for grants, software development and DevOps.

Open `index.html` directly or serve it through GitHub Pages. No build service, account, API key or backend is needed. Searches stay in the browser.

## Features

- Search abbreviations, full names and plain-language meanings.
- Exact abbreviation matches appear first; matching ignores case and punctuation.
- Common-term shortcuts, browse-all and load-more controls.
- Multiple meanings and unverified full forms are labeled.
- Share a lookup using `?q=RBAC`.
- Copy a definition. Press `/` to focus search and Escape to clear.
- Responsive, keyboard-accessible interface without external dependencies or analytics.

This is a personal reference, not official policy or a declaration that a tool has been deployed. The published file contains definitions only, with no meeting notes, screenshots, internal service links or credentials.

## Publishing

Put `index.html` at the repository root. In GitHub Settings > Pages, select **Deploy from a branch**, **main**, **/(root)**, and save.

## Local checks

Run `node test-search.mjs` in the local authoring folder. The standalone `index.html` is the only file required to run the app.
