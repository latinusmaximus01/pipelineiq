# PipelineIQ — Smart CRM

A fast, beautiful, offline-capable CRM that runs entirely in your browser. No backend, no database, no subscription. Just open it and go.

**[🚀 Live Demo →](https://YOUR-USERNAME.github.io/pipelineiq/)**

![PipelineIQ Dashboard](https://img.shields.io/badge/PWA-Ready-38bdf8?style=flat-square) ![No Backend](https://img.shields.io/badge/No%20Backend-Required-34d399?style=flat-square) ![Single File](https://img.shields.io/badge/Single%20File-App-a78bfa?style=flat-square)

---

## ✨ Features

### Pipeline & Deals
- **Kanban pipeline board** — Lead → Qualified → Proposal → Negotiation → Won → Lost
- **Deal cards** with value, contact, close date, lead source, deal age in days
- **Filter by category** (SaaS, Services, Product, Consulting) and **sort** by value, close date, or age
- **Lost deal tracking** with reason (Price, Competitor, Timing, Budget, etc.)
- **Lead source tracking** (Inbound, Referral, Cold Outreach, Social, Event, Partner)
- **Deal age** shown on every card

### Contacts
- Full contact management with name, email, phone, company, status
- **Status tiers**: Lead → Prospect → Customer
- **Sort** by name, company, or status (clickable column headers)
- **Filter** by status tab
- **Interaction log** — log calls, emails, meetings, and notes per contact
- **Notes** field per contact
- **Import contacts from CSV** — any standard export (duplicate detection built in)
- **Duplicate detection** when adding contacts manually
- Delete contact also removes linked deals from pipeline

### Dashboard
- **Revenue Goal** progress bar — set your target and track won revenue against it
- **Clickable stat cards** — click any card for a detailed breakdown drawer:
  - Open Pipeline → deals by stage
  - Won Revenue → all closed deals
  - Weighted Pipeline → probability-adjusted forecast per deal
  - Win Rate → stage breakdown chart + benchmark comparison
  - Total Contacts → grouped by Lead / Prospect / Customer
- Pipeline by stage bar chart
- Recent deals + recent activity feed
- Customer cards with linked deal values

### Customers View
- Dedicated view for all `Customer` status contacts
- Shows linked deals with stage and value
- Contact details (email, phone, notes)

### Tasks
- Add tasks with **priority** (High / Medium / Low), due date, linked deal/contact
- **Overdue** tasks highlighted in red
- One-click checkbox to mark complete
- Edit and delete tasks

### Forecast
- **6-month pipeline forecast** grouped by close date, probability-weighted
- **Lost deal analysis** — reasons breakdown chart
- **Overdue close dates** — deals past their expected close
- **Export all deals to CSV** for spreadsheet analysis

### App
- **Dark / Light mode** toggle (🌙 / ☀️)
- **Search** across all deals and contacts
- **PWA** — installable on iOS, Android, and desktop
- **Offline capable** — works without internet after first load
- **Activity feed** — every action logged with timestamp

---

## 🚀 Deploy to GitHub Pages (5 minutes)

### Option A — GitHub UI (no Git required)

1. **Create a new repository** at [github.com/new](https://github.com/new)
   - Name: `pipelineiq` (or anything you like)
   - Set to **Public**
   - Click **Create repository**

2. **Upload files** — drag and drop all files from this ZIP into the repository:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-*.png` (all icon files)
   - `.github/workflows/deploy.yml`

3. **Enable GitHub Pages**:
   - Go to **Settings → Pages**
   - Source: **GitHub Actions**
   - Click **Save**

4. **Wait ~60 seconds** then visit:
   ```
   https://YOUR-USERNAME.github.io/pipelineiq/
   ```

That's it! Every time you push changes to `main`, the app auto-deploys.

---

### Option B — Git command line

```bash
# Clone your new empty repo
git clone https://github.com/YOUR-USERNAME/pipelineiq.git
cd pipelineiq

# Copy all PipelineIQ files into this folder
# (index.html, manifest.json, sw.js, icon-*.png, .github/)

# Push
git add .
git commit -m "Initial PipelineIQ deployment"
git push origin main
```

Then enable GitHub Pages: **Settings → Pages → GitHub Actions → Save**

---

## 📱 Installing as an App

| Platform | Instructions |
|----------|-------------|
| **iPhone / iPad** | Safari → Share button → "Add to Home Screen" |
| **Android** | Chrome → Menu (⋮) → "Add to Home Screen" or "Install App" |
| **Desktop (Chrome/Edge)** | Click the install icon (⊕) in the address bar |

Once installed, PipelineIQ works fully offline.

---

## 📂 File Structure

```
pipelineiq/
├── index.html          # Complete app (all JS/CSS inline, no build step)
├── manifest.json       # PWA manifest (icons, display mode, shortcuts)
├── sw.js               # Service worker (offline caching)
├── icon-72.png         # App icons (8 sizes for all platforms)
├── icon-96.png
├── icon-128.png
├── icon-144.png
├── icon-152.png
├── icon-192.png
├── icon-384.png
├── icon-512.png
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions auto-deploy workflow
```

---

## 🔒 Data & Privacy

- **All data is stored in memory only** — nothing is sent to any server
- Refreshing the page resets to demo data
- To persist data between sessions, export to CSV regularly using the **⬇ Export CSV** button in Forecast view
- No analytics, no tracking, no ads

---

## 🛠 Customising

### Change the demo data
Edit the `seedData()` function near the top of `index.html` to pre-populate your own deals and contacts.

### Change the revenue goal default
Find `let salesGoal = 100000;` in `index.html` and change `100000` to your target.

### Change colours / theme
CSS variables are at the top of the `<style>` block:
```css
--blue:   #38bdf8;
--green:  #34d399;
--yellow: #fbbf24;
--coral:  #f87171;
--purple: #a78bfa;
```

---

## 📄 License

MIT — free to use, modify, and distribute.
