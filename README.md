# OnionKimchi Labs — Atlassian Marketplace Docs, Legal & Icon Asset Kit (`docs-site/`)

Zero-build, zero-dependency static documentation, legal/trust pages, and 144×144 vector app icons for all **10 Runs on Atlassian** Forge apps published by **OnionKimchi Labs**.

- **Live GitHub Pages URL:** `https://onionkimchi.github.io/onionkimchi-labs-docs/`
- **Vendor:** OnionKimchi Labs
- **Support & Security Email:** `jungjung21b@gmail.com`
- **Effective Date:** December 24, 2026 · **Jurisdiction:** Republic of Korea

---

## Included Apps (10 Total — 7 Jira Cloud + 3 Confluence Cloud)

### Jira Cloud (7 Apps)
1. **Worklog Lite** — `worklog-lite.html` · `assets/worklog-lite-icon.svg`
2. **CheckGate** — `checkgate.html` · `assets/checkgate-icon.svg`
3. **StatusFlow** — `statusflow.html` · `assets/statusflow-icon.svg`
4. **SafeTemplates** — `safetemplates.html` · `assets/safetemplates-icon.svg`
5. **FairCover** — `faircover.html` · `assets/faircover-icon.svg`
6. **ReleasePulse** — `releasepulse.html` · `assets/releasepulse-icon.svg`
7. **TargetClock** — `targetclock.html` · `assets/targetclock-icon.svg`

### Confluence Cloud (3 Apps)
8. **TableLite** — `tablelite.html` · `assets/tablelite-icon.svg`
9. **SignOff Lite** — `signoff-lite.html` · `assets/signoff-lite-icon.svg`
10. **FreshGuard** — `freshguard.html` · `assets/freshguard-icon.svg`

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
| **ReleasePulse** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/releasepulse.html` | `assets/releasepulse-icon.svg` |
| **TargetClock** | Jira Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/targetclock.html` | `assets/targetclock-icon.svg` |
| **TableLite** | Confluence Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/tablelite.html` | `assets/tablelite-icon.svg` |
| **SignOff Lite** | Confluence Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/signoff-lite.html` | `assets/signoff-lite-icon.svg` |
| **FreshGuard** | Confluence Cloud | `https://onionkimchi.github.io/onionkimchi-labs-docs/freshguard.html` | `assets/freshguard-icon.svg` |

### Shared Suite & Legal URLs (Same for All 10 Apps)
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
- `index.html` — Suite landing page showcasing all 10 Runs on Atlassian apps (Jira Cloud [7] & Confluence Cloud [3])
- `worklog-lite.html`, `checkgate.html`, `statusflow.html`, `safetemplates.html`, `faircover.html`, `releasepulse.html`, `targetclock.html` — Jira Cloud app documentation pages
- `tablelite.html`, `signoff-lite.html`, `freshguard.html` — Confluence Cloud app documentation pages
- `privacy.html` — Marketplace-compliant Privacy Policy & Security Statement (all 10 apps)
- `terms.html` — End User License Agreement (EULA) & Terms of Service (all 10 apps)
- `support.html` — Support hours, SLA, bug report checklist & Enterprise Security Questionnaire (VRA)
- `styles.css` — Shared responsive Atlassian-inspired stylesheet (zero external dependencies)
- `assets/*.svg` — Ten 144×144 vector app icons
