# Atlassian Marketplace Docs, Legal & Icon Asset Kit (`docs-site/`)

Zero-build, zero-dependency static documentation, legal/trust pages, and 144×144 vector app icons for our 3 **Runs on Atlassian** Jira Cloud Forge apps:
- **Worklog Lite** (`worklog-lite.html` · `assets/worklog-lite-icon.svg`)
- **CheckGate** (`checkgate.html` · `assets/checkgate-icon.svg`)
- **StatusFlow** (`statusflow.html` · `assets/statusflow-icon.svg`)

---

## Before You Publish (1-Minute Placeholder Replace)

Search and replace these placeholders across `docs-site/*.html` before going live:
- `[YOUR_VENDOR_NAME]` → Your Marketplace Partner / Vendor display name
- `[YOUR_SUPPORT_EMAIL]` → Your active support & privacy email address (e.g., `support@yourdomain.com`)
- `[EFFECTIVE_DATE, e.g., January 1, 2026]` → Actual policy effective date in `privacy.html` and `terms.html`
- `[YOUR_JURISDICTION, e.g., State of Delaware, USA / Republic of Korea]` → Your governing law jurisdiction in `terms.html`

> **Tip for App Icons:** Atlassian Marketplace accepts 144×144 PNG (or 288×288 @2x PNG) icons. You can open each SVG in `assets/` in Chrome/Edge or use any SVG-to-PNG converter to export crisp 144×144 and 288×288 PNGs if the Partner Portal requires PNG upload.

---

## 3-Step Free Deployment (GitHub Pages or Cloudflare Pages)

### Step 1: Push `docs-site/` to a GitHub Repository
Create a public GitHub repository (for example, `forge-lite-docs`) and push the contents of `docs-site/` to the root of the `main` branch (or keep `docs-site/` as a subfolder inside your monorepo).

```powershell
cd C:\Users\jungj\.gemini\antigravity\scratch\forge-apps\docs-site
git init
git add .
git commit -m "Initial Atlassian Marketplace docs, legal pages, and app icons"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USER>/forge-lite-docs.git
git push -u origin main
```

### Step 2: Enable Free HTTPS Hosting
Choose **either** GitHub Pages or Cloudflare Pages (both are $0/month with automatic HTTPS):

- **Option A — GitHub Pages (Fastest):**
  1. Open your repo on GitHub → **Settings → Pages**.
  2. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
  3. Select branch `main` and folder `/ (root)` → click **Save**.
  4. Your site goes live in ~60 seconds at `https://<YOUR_GITHUB_USER>.github.io/forge-lite-docs/`.

- **Option B — Cloudflare Pages (Custom Domain + Global CDN):**
  1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages → Create → Pages → Connect to Git**.
  2. Select your repo, leave **Build command** blank, and set **Build output directory** to `/` (or `docs-site` if deploying from a monorepo).
  3. Click **Save and Deploy**. Your site goes live at `https://<project-name>.pages.dev/` (custom domain optional).

### Step 3: Paste Live URLs into Atlassian Marketplace Partner Console
In [Atlassian Marketplace Partner Portal](https://marketplace.atlassian.com/manage) → select each app → **App details / Support / Legal**, paste the corresponding live URLs (replace `<BASE_URL>` with your GitHub Pages or Cloudflare Pages URL):

| Marketplace Console Field | Worklog Lite | CheckGate | StatusFlow |
| :--- | :--- | :--- | :--- |
| **Documentation URL** | `<BASE_URL>/worklog-lite.html` | `<BASE_URL>/checkgate.html` | `<BASE_URL>/statusflow.html` |
| **Privacy Policy URL** | `<BASE_URL>/privacy.html` | `<BASE_URL>/privacy.html` | `<BASE_URL>/privacy.html` |
| **EULA / Terms URL** | `<BASE_URL>/terms.html` | `<BASE_URL>/terms.html` | `<BASE_URL>/terms.html` |
| **Support URL** | `<BASE_URL>/support.html` | `<BASE_URL>/support.html` | `<BASE_URL>/support.html` |
| **Vendor / Suite Homepage** | `<BASE_URL>/` | `<BASE_URL>/` | `<BASE_URL>/` |

---

## Included Files
- `index.html` — Suite landing page showcasing all 3 Runs on Atlassian apps & transparent pricing
- `worklog-lite.html` — Worklog Lite user guide, modules, permissions, pricing & FAQ
- `checkgate.html` — CheckGate user guide, Markdown syntax, workflow validator setup, permissions & FAQ
- `statusflow.html` — StatusFlow user guide, Business Hours, Dashboard Gadget, read-only permissions & FAQ
- `privacy.html` — Marketplace-compliant Privacy Policy & Security Statement (all 3 apps)
- `terms.html` — End User License Agreement (EULA) & Terms of Service
- `support.html` — Support hours, SLA, bug report checklist & Enterprise Security Questionnaire (VRA)
- `styles.css` — Shared responsive Atlassian-inspired stylesheet (zero external dependencies)
- `assets/worklog-lite-icon.svg`, `assets/checkgate-icon.svg`, `assets/statusflow-icon.svg` — 144×144 vector app icons
