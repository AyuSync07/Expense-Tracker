# Personal Expense Tracker

**A minimalist, privacy-first personal finance dashboard for setting linked budgets, logging daily expenses, and understanding spending habits — with zero accounts, zero backend, and zero bloat.**

![React](https://img.shields.io/badge/React-19.3-61DAFB?style=flat-square&labelColor=18181b&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?style=flat-square&labelColor=18181b&logo=vite&logoColor=FFD62E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4.3-06B6D4?style=flat-square&labelColor=18181b&logo=tailwindcss&logoColor=38BDF8)
![Storage](https://img.shields.io/badge/Storage-localStorage-E34F26?style=flat-square&labelColor=18181b&logo=html5&logoColor=F97316)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-10B981?style=flat-square&labelColor=18181b&logo=vercel&logoColor=white)

[![Open Live Demo](./assets/live-demo.svg)](https://expense-tracker-nine-gray-57.vercel.app)

---

## About

**Personal Expense Tracker** is a dark-mode monochrome web app built for people who want clarity over their money without handing their data to a third-party server or wrestling with bloated spreadsheets.

Everything starts cleanly at **₹0** until you define your own targets. Set a daily, monthly, or yearly limit and the other two calculate automatically (`1 Month = 30 Days`, `1 Year = 12 Months`). Daily overspend alerts stay decoupled from your monthly total, so going slightly over your allowance today only flags the daily view — your monthly budget stays calm as long as you're still on track for the month.

All records, budgets, and profile preferences stay strictly in your browser via `localStorage`, with one-click CSV exports whenever you need your numbers in Excel or Google Sheets. A first-run interactive spotlight tour seeds temporary sample data so you can explore every feature and chart immediately, then clears it back to a fresh slate the moment you finish.

---

## Architecture

```mermaid
flowchart LR
    User["User (Desktop & Mobile)"] --> Header["Header & Navigation<br/>(Profile · Date Picker · Tabs)"]
    Header --> App["App State Orchestrator<br/>(src/App.jsx)"]
    App --> Budgets["BudgetsView<br/>(Linked Limits & Alerts)"]
    App --> Expenses["ExpensesView<br/>(Form · Ledger · CSV Export)"]
    App --> Analytics["AnalyticsView<br/>(SVG Donut · Bar Chart · Report)"]
    App --> Tour["InteractiveTour<br/>(8-Step SVG Spotlight Cutout)"]
    App <--> Store[("Browser localStorage<br/>Expenses · Budgets · Profile")]
    Tour -.->|Temporary Demo Seed| App
```

---

## Core Features

| Feature | What It Does |
| --- | --- |
| **3-Way Linked Budgets** | Set Daily, Monthly, or Yearly targets — the other two stay mathematically synced (`Monthly = Daily × 30`, `Yearly = Monthly × 12`). Budgets start at **₹0** until defined. |
| **Decoupled Health Alerts** | Daily budget warnings evaluate *today only*; monthly warnings evaluate the *calendar month*. Exceeding a daily limit turns only Daily red while Monthly remains green if within target. |
| **Category Budget Limits** | Assign optional monthly limits per category (`Equipment & Tech`, `Food & Dining`, `Utilities & Bills`, `Transportation`, `Health & Fitness`, `Miscellaneous`), scaled automatically to the active period. |
| **Fast Expense Logging** | Add entries with description, amount (`₹`), category, optional note, and past-only date picker with a quick `Set to Today` shortcut and `[Enter]` submission. |
| **Strict Past-Only Date Scoping** | Future dates are blocked across all pickers. Backdated expenses stay isolated to their specific date view instead of cluttering today's total. |
| **Mobile-First Responsive UX** | Desktop displays a multi-column ledger table and top tab navigation. Mobile switches to a sticky bottom tab bar, clean `•••` overflow menu, collapsible `+ Log New Expense` action, segmented budget hero card, and wallet-style transaction feed. |
| **Zero-Bloat Analytics** | Pure responsive SVG Donut Chart and Daily Spending Bar Chart with hover tooltips, plain-English metrics (*Total Spent*, *Average Per Day*, *Heaviest Spending Day*), category sorting, and aesthetic empty states. |
| **Interactive Onboarding Tour** | 8-step guided tour with an unblurred SVG cutout mask, glowing highlight ring, bouncing directional beacon, required profile name step on first visit, keyboard navigation (`ArrowLeft`, `ArrowRight`, `Enter`, `Escape`), and temporary demo data seeding. Replay anytime via **`? Quick Tour`** (jumps straight to Step 2). |
| **Search, Filter & CSV Export** | Filter by category, search by name or note, switch between `Selected Date`, `This Month`, and `All Time`, delete entries, and export both the expense ledger and analytics summary as CSV. |

---

## Standard Tracker vs. This Project

| Aspect | Typical Expense Tracker | Personal Expense Tracker |
| --- | --- | --- |
| **Privacy & Auth** | Mandatory account signup & cloud storage | 100% local in browser (`localStorage`), no login required |
| **Budget Setup** | Independent manual numbers per period | Linked Daily / Monthly / Yearly math with independent alert scopes |
| **Charts & Weight** | Heavy external charting bundles | Pure hand-crafted SVG donut & bar charts |
| **Onboarding** | Static text popup or blank screen | Unblurred SVG spotlight tour with auto-seeded demo data & auto-reset |
| **Mobile Experience** | Shrunk horizontal-scroll table | Native card feed, sticky bottom bar & segmented budget switcher |
| **Copy & Metrics** | Financial jargon | Plain-English stats (*Heaviest Spending Day*, *Average Spent Per Day*) |

---

## Key Technical Highlights

1. **Unblurred SVG Cutout Spotlight & Dynamic Target Resolution:** Replaced full-screen blackout overlays and `backdrop-filter: blur` layers with a live SVG `<mask>` cutout paired with visibility-aware target measurement (`rect.width > 0 && rect.height > 0`), keeping highlighted UI elements razor-sharp across desktop and mobile breakpoints.
2. **Ephemeral Tour Data Seeding Without Polluting User State:** `App.jsx` isolates `realExpenses` / `realBudgets` from `activeExpenses` / `activeBudgets` during the tour. Users explore populated charts and ledgers on first load, and finishing or skipping the tour cleanly restores their actual persisted state without overwriting `localStorage`.
3. **Decoupled Period Calculations & Past-Only Date Guards:** Daily, monthly, and yearly totals are calculated independently against their respective limits rather than sharing a single flag. All date inputs enforce `max={todayStr}` plus runtime guards so future entries cannot be recorded and backdated logs remain scoped to their own date.

---

## Project Structure

```text
Expense-Tracker/
├── package.json              # Root workspace scripts (dev, build, preview)
├── vercel.json               # Vercel build & SPA rewrite configuration
└── expense-tracker/
    ├── index.html            # Entry point (Geist, JetBrains Mono, Material Symbols)
    ├── vite.config.js        # Vite + React + Tailwind CSS v4 config
    ├── vercel.json           # Sub-directory Vercel configuration
    └── src/
        ├── App.jsx           # State orchestration, localStorage sync & tour seeding
        ├── data.js           # Categories, monochrome palette & tour demo dataset
        ├── index.css         # Tailwind v4 styles & tour keyframe animations
        └── components/
            ├── Header.jsx          # Adaptive desktop/mobile header, profile modal & bottom nav
            ├── BudgetsView.jsx     # Linked budget cards, segmented mobile hero & progress bar
            ├── ExpensesView.jsx    # Date-scoped filter bar, entry form, card feed & ledger table
            ├── AnalyticsView.jsx   # Plain-English KPIs, SVG donut/bar charts & CSV report
            └── InteractiveTour.jsx # 8-step SVG spotlight onboarding flow
```

---

## Quickstart

### Prerequisites
- **Node.js** 18+ and **npm**

### Local Setup

```bash
# 1. Install app dependencies
npm --prefix expense-tracker install

# 2. Start the development server
npm run dev
```

Open `http://localhost:5173` in your browser. The app binds to `--host 0.0.0.0`, so you can also preview it on your phone over the same Wi-Fi network.

### Other Commands

| Command | Description |
| --- | --- |
| `npm run build` | Builds the production bundle into `expense-tracker/dist` |
| `npm run preview` | Serves the production build locally |
| `npm --prefix expense-tracker run lint` | Runs `oxlint` checks |

### First-Run Demo Behavior
No demo credentials are needed — open the app and the **interactive tour** automatically starts on Step 1:
- Enter your name to personalize the header and avatar initials.
- Step through Budgets, Expenses, and Analytics pre-loaded with sample data.
- Click **Start Tracking** (or skip) to reset cleanly to **₹0** with your own records.

---

## Data Persistence

All data is stored client-side in your browser under these `localStorage` keys:

| Key | Purpose |
| --- | --- |
| `stitch_expense_tracker_data` | Recorded expense entries |
| `stitch_expense_tracker_budgets` | Base monthly budget and per-category limits |
| `stitch_expense_tracker_user` | Display name shown in the header and profile avatar |
| `has_completed_tour` | Tracks whether first-run onboarding has been completed |

Use the **Clear Data** button in the header (or the `•••` menu on mobile) anytime to wipe all expenses and reset budgets back to zero.

---

## Deployment (Vercel)

The repository is pre-configured for zero-friction Vercel deployment via [`vercel.json`](./vercel.json):

- **Framework Preset:** `Vite`
- **Install Command:** `npm --prefix expense-tracker install`
- **Build Command:** `npm --prefix expense-tracker run build`
- **Output Directory:** `expense-tracker/dist`
- **SPA Routing:** Rewrites all routes to `/index.html`

Import the GitHub repository in [Vercel](https://vercel.com) and click **Deploy** — pushes to `main` automatically trigger new deployments.

---

## Tech Stack

- **UI Framework:** React 19
- **Build Tool:** Vite 8
- **Styling:** Tailwind CSS v4 (dark monochrome zinc palette)
- **Typography:** Geist & JetBrains Mono
- **Icons:** Google Material Symbols Outlined
- **Linting:** Oxlint
- **Hosting:** Vercel
