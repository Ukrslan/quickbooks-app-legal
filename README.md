# QuickBooks App — Legal Pages

Public legal pages (Privacy Policy and EULA) required for unlocking **Intuit production credentials** for a QuickBooks → BigQuery sync app.

**This repository is PUBLIC and contains only the legal documents.**

---

## 1. Step-by-Step: Create the Repository

### Option A: GitHub Web Interface

1. **Create new repository**
   - Go to [github.com/new](https://github.com/new)
   - **Repository name:** `quickbooks-app-legal` (or your choice)
   - **Description:** `Privacy Policy and EULA for QuickBooks sync app`
   - **Visibility:** **Public**
   - Do **not** add a README, .gitignore, or license (we're adding our own)
   - Click **Create repository**

2. **Clone and add files**
   ```bash
   git clone https://github.com/YOUR_USERNAME/quickbooks-app-legal.git
   cd quickbooks-app-legal
   ```
   Copy `docs/privacy-policy.md` and `docs/eula.md` into the repo, or create them as shown in the [File Structure](#2-exact-file-structure) section below.

3. **Commit and push**
   ```bash
   git add .
   git commit -m "Add Privacy Policy and EULA"
   git branch -M main
   git push -u origin main
   ```

### Option B: Using `gh` CLI

```bash
# Create public repo (from the folder containing docs/)
gh repo create quickbooks-app-legal --public --source=. --push

# Or create empty, then push
gh repo create quickbooks-app-legal --public
git init
git add .
git commit -m "Add Privacy Policy and EULA"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/quickbooks-app-legal.git
git push -u origin main
```

---

## 2. Exact File Structure

```
quickbooks-app-legal/
├── README.md              # This file (setup instructions)
└── docs/
    ├── privacy-policy.md
    └── eula.md
```

### Why use `/docs`?

- **GitHub Pages** supports "Deploy from a branch" with `/docs` as the publishing source
- Keeps legal content separate from repository metadata (README, etc.)
- When `/docs` is selected, GitHub serves its contents as the site root
- Produces clean URLs: `.../privacy-policy.html`, `.../eula.html`

---

## 3. Content Templates

The `docs/` folder contains minimal but **production-acceptable** templates tailored to a QuickBooks → BigQuery serverless sync app.

**Included:**
- **Data collected:** QuickBooks financial data via OAuth (invoices, customers, etc.)
- **How data is used:** Sync to user's own BigQuery project
- **No resale or sharing** of data
- **Contact email placeholder:** Replace `[your-email@example.com]` and `[DATE]` before going live

Edit both files and replace placeholders before submitting URLs to Intuit.

---

## 4. Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)` → change to **`/docs`**
3. Click **Save**

**Verification:** Wait 2–5 minutes. The site builds in the background. Check the Pages section for a green "Your site is live at..." message.

---

## 5. Final URL Format

Your public URLs will be:

```
https://YOUR_USERNAME.github.io/quickbooks-app-legal/privacy-policy.html
https://YOUR_USERNAME.github.io/quickbooks-app-legal/eula.html
```

**Example** (if username is `acme` and repo is `quickbooks-app-legal`):

```
https://acme.github.io/quickbooks-app-legal/privacy-policy.html
https://acme.github.io/quickbooks-app-legal/eula.html
```

Use these exact URLs when completing the Intuit Developer Portal production unlock tasks.

---

## 6. Verification Checklist

Before submitting URLs to Intuit, confirm:

| Check | How to verify |
|-------|----------------|
| ☐ Loads over **HTTPS** | URL bar shows padlock; starts with `https://` |
| ☐ **No login required** | Open URL in a fresh/incognito window—page loads without signing in |
| ☐ **Works in Incognito** | Test in incognito/private mode to ensure no cookie/session dependency |
| ☐ **Content visible** | Privacy Policy and EULA text render correctly |
| ☐ **Public access** | Share link with another device or person; they can view without your GitHub login |

---

## Quick Test

```bash
# Replace with your username and repo name
curl -sI https://YOUR_USERNAME.github.io/quickbooks-app-legal/privacy-policy.html | head -1
# Expect: HTTP/2 200
```

---

## Intuit Developer Portal

When completing production unlock tasks:

1. **End-user license agreement URL:**  
   `https://YOUR_USERNAME.github.io/quickbooks-app-legal/eula.html`

2. **Privacy policy URL:**  
   `https://YOUR_USERNAME.github.io/quickbooks-app-legal/privacy-policy.html`

Both must be publicly accessible over HTTPS. This repository meets those requirements when GitHub Pages is enabled with the `/docs` folder.
