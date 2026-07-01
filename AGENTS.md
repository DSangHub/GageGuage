# GageGuage

## Cursor Cloud specific instructions

### What this repo is
This repository is a **single static HTML landing page** for a product called "GageGuage". The entire page (HTML + inline CSS + inline SVG) lives inside `README.md`. There is intentionally **no** `package.json`, build system, backend, test suite, or dependency to install.

Note: `README.md` starts with a Markdown heading line (`# GageGuage ...`) immediately before `<!DOCTYPE html>`. Browsers render the embedded HTML fine; that leading text is expected.

### Running / previewing the page
There is nothing to build. To preview it in a browser, serve the HTML with any static file server. Since the source is `README.md` (not `index.html`), copy it to an `index.html` in a scratch dir and serve that:

```
mkdir -p /tmp/gageguage-preview
cp README.md /tmp/gageguage-preview/index.html
cd /tmp/gageguage-preview && python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Use a scratch dir (not the repo) so no untracked files land in the working tree.

### Lint / test / build
None exist. There is no linter, no test runner, and no build step configured in this repo.
