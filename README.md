# KCSG AUTO COACH — Website

Static public information website for GitHub Pages. Keep the application source repository private.

## Files
- `index.html`: app information
- `privacy.html`: privacy policy draft; **must be completed before publication**
- `contact.html`: contact page; **must be completed before publication**
- `style.css`: styling

## Before publishing
1. Replace all `[PLACEHOLDER]` text in `privacy.html` and `contact.html`.
2. Verify data categories, hosting, retention, deletion, access roles and safeguards against the actual implementation.
3. Review consent procedures for underage athletes with the responsible organization and parents/guardians.
4. Do not claim safeguards or features that are not implemented.
5. In GitHub: repository **Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save**.
6. Verify the published pages over HTTPS.

Use the homepage URL as Website and `privacy.html` as Privacy Policy in the Intervals.icu OAuth application request. The OAuth Redirect URI must be the real backend callback endpoint, not the homepage or static site.

GitHub Pages guide: https://docs.github.com/en/pages/quickstart
