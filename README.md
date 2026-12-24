# OnionKimchi Labs — Atlassian Marketplace Docs, Legal & Icon Asset Kit (`docs-site/`)

Zero-build, zero-dependency static documentation, legal/trust pages, and 144×144 vector app icons for all **7 Runs on Atlassian** Forge apps published by **OnionKimchi Labs**.

- **Live GitHub Pages URL:** `https://onionkimchi.github.io/onionkimchi-labs-docs/`
- **Vendor:** OnionKimchi Labs
- **Support & Security Email:** `jungjung21b@gmail.com`
- **Effective Date:** December 24, 2026 · **Jurisdiction:** Republic of Korea

---

## Included Apps (7 Total — 5 Jira Cloud + 2 Confluence Cloud)

### Jira Cloud (5 Apps)
1. **Worklog Lite** — `worklog-lite.html` · `assets/worklog-lite-icon.svg`
2. **CheckGate** — `checkgate.html` · `assets/checkgate-icon.svg`
3. **StatusFlow** — `statusflow.html` · `assets/statusflow-icon.svg`
4. **SafeTemplates** — `safetemplates.html` · `assets/safetemplates-icon.svg`
5. **FairCover** — `faircover.html` · `assets/faircover-icon.svg`

### Confluence Cloud (2 Apps)
6. **TableLite** — `tablelite.html` · `assets/tablelite-icon.svg`
7. **SignOff Lite** — `signoff-lite.html` · `assets/signoff-lite-icon.svg`

---

## Live URLs for Atlassian Marketplace Partner Console

Paste these live URLs directly into each app's **App details / Support / Legal** settings in the [Atlassian Marketplace Partner Portal](https://marketplace.atlassian.com/manage):

| App | Product | Documentation URL | Icon Asset (144×144 SVG) |
| :--- | :--- | :--- | :--- |
| **Worklog Lite** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/worklog-lite.html` | `assets/worklog-lite-icon.svg` |
| **CheckGate** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/checkgate.html` | `assets/checkgate-icon.svg` |
| **StatusFlow** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/statusflow.html` | `assets/statusflow-icon.svg` |
| **SafeTemplates** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/safetemplates.html` | `assets/safetemplates-icon.svg` |
| **FairCover** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/faircover.html` | `assets/faircover-icon.svg` |
| **TableLite** | Confluence Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/tablelite.html` | `assets/tablelite-icon.svg` |
| **SignOff Lite** | Confluence Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/signoff-lite.html` | `assets/signoff-lite-icon.svg` |

### Shared Suite & Legal URLs (Same for All 7 Apps)
- **Vendor / Suite Homepage:** `https://onionkimchi.github.io/onionkimchi-labs-docs/`
- **Privacy Policy & Security Statement:** `https://onionkimchi.github.io/onionkimchi-labs-docs/privacy.html`
- **EULA / Terms of Service:** `https://onionkimchi.github.io/onionkimchi-labs-docs/terms.html`
- **Support, SLA & Enterprise Security FAQ (VRA):** `https://onionkimchi.github.io/onionkimchi-labs-docs/support.html`

> **Tip for App Icons:** Atlassian Marketplace accepts 144×144 PNG (or 288×288 @2x PNG) icons. Open any SVG in `assets/` in a browser or SVG-to-PNG converter to export crisp 144×144 / 288×288 PNGs when uploading to the Partner Portal.

---

## Deploying Updates to GitHub Pages

```powershell
cd C:\Users\jungj\.gemini\antigravity\scratch\forge-apps\docs-site
git status
git add .
git commit -m "Expand OnionKimchi Labs docs site with Wave 2 apps (7 apps total)"
git push origin main
```

GitHub Pages rebuilds automatically in ~30–60 seconds with zero build step and zero external dependencies.

---

## File Inventory
- `index.html` — Suite landing page showcasing all 7 Runs on Atlassian apps (Jira Cloud [5] & Confluence Cloud [2])
- `worklog-lite.html`, `checkgate.html`, `statusflow.html`, `safetemplates.html`, `faircover.html` — Jira Cloud app documentation pages
- `tablelite.html`, `signoff-lite.html` — Confluence Cloud app documentation pages
- `privacy.html` — Marketplace-compliant Privacy Policy & Security Statement (all 7 apps)
- `terms.html` — End User License Agreement (EULA) & Terms of Service (all 7 apps)
- `support.html` — Support hours, SLA, bug report checklist & Enterprise Security Questionnaire (VRA)
- `styles.css` — Shared responsive Atlassian-inspired stylesheet (zero external dependencies)
- `assets/*.svg` — Seven 144×144 vector app icons
