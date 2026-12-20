# Legal static site (GitHub Pages)

Public HTML for Privacy Policy, Terms of Use, and account deletion requests.

- Source of truth drafts: `docs/legal/*.md`
- Published URLs: `docs/legal/PUBLIC_URLS.md`
- Deploy workflow: `.github/workflows/deploy-legal-pages.yml` → `gh-pages`
- Ops / monitors: `docs/setup/OPERATIONS_RUNBOOK.md`

## Security notes (GitHub Pages)

GitHub Pages does **not** let this repo set arbitrary HTTP response headers (HSTS, CSP via header, `X-Frame-Options`, etc.). What we can do in static HTML:

- `Referrer-Policy` via `<meta name="referrer" …>`
- CSP via `<meta http-equiv="Content-Security-Policy" …>` — **no** `'unsafe-inline'` / `'unsafe-eval'`; no scripts on these pages
- External links (if added later): always `rel="noopener noreferrer"` (and `target="_blank"` only when needed)

HSTS remains under GitHub’s HTTPS edge. Do not add inline `<script>` or inline event handlers — they would break the CSP meta.

Local preview: open `index.html` in a browser (relative asset paths), or serve the folder:

```bash
npx --yes serve legal-site
```
