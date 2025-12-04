<div align="center">

  <img src="public/finsage-logo-transparent.png" alt="FinSage" height="96" />
  
  <h1>FinSage</h1>
  
  <p>
    Smart financial management for students and young professionals.<br/>
    AI-assisted budgeting, insights, alerts, and more.
  </p>

  <p>
    <a href="#-key-features"><img src="https://img.shields.io/badge/Features-AI%20Insights%20%7C%20Budgeting%20%7C%20PWA-1E40AF" alt="Features"/></a>
    <a href="https://vitejs.dev"><img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite"/></a>
    <a href="https://react.dev"><img src="https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white" alt="React"/></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/></a>
    <a href="https://tailwindcss.com"><img src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind"/></a>
    <a href="https://ui.shadcn.com/"><img src="https://img.shields.io/badge/shadcn--ui-%20-000000" alt="shadcn-ui"/></a>
    <a href="https://supabase.com"><img src="https://img.shields.io/badge/Supabase-Edge%20Functions-3ECF8E?logo=supabase&logoColor=white" alt="Supabase"/></a>
  </p>

</div>

---

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Screens](#-screens)
- [Getting Started](#-getting-started)
- [Environment](#-environment)
- [Supabase & AI Functions](#-supabase--ai-functions)
- [Project Structure](#-project-structure)
- [Deployment](#-deployment)
- [Security](#-security)
- [Contributing](#-contributing)

## ✨ Overview
FinSage is a mobile-first PWA that helps you track transactions, plan budgets, set goals, and gain AI-generated insights. It includes tailored onboarding for students or employed users and a smooth app-like experience with installability and offline basics.

## 🚀 Key Features
- 🔐 Authentication & Profiles (Supabase Auth)
  - Sign up, sign in, reset password
  - Profile: full name, university, student status
  - Onboarding gate via `ProtectedRoute`
- 💳 Transactions
  - List, detail, add transaction
  - AI category suggestions (`ai-categorize`)
- 📊 Budgeting
  - Category budgets with progress bars/rings
  - Total vs. spent overview, monthly income context
  - AI budget suggestions (`ai-insights`)
- 🧠 Insights
  - One-click AI insights on spending patterns (`ai-insights`)
- 📈 Predictions & Alerts
  - Expense prediction (`ai-predict`)
  - Velocity-based overspending alerts (`ai-velocity-alerts`)
- 🎯 Goals & Reports
  - Goal planning UI and report visualizations (Chart.js/Recharts)
- 🧮 Tax Calculator
  - Interactive tax calculator page
- 📱 PWA
  - Manifest + Service Worker, mobile-friendly UI

## 🧱 Architecture
- Frontend: React 18 + TypeScript + Vite
- State/Data: TanStack Query
- UI: Tailwind CSS, shadcn/ui, Radix, lucide-react icons
- Charts: Chart.js (react-chartjs-2), Recharts
- Backend: Supabase (Auth, DB, Edge Functions)
- AI: Supabase Edge Functions for categorize/insights/predict/alerts
- PWA: `manifest.json` + `sw.js`

High-level flow:

```text
User → React Router (App.tsx) → ProtectedRoute → Pages
        ↑                                  ↓
     AuthContext ↔ Supabase Auth        TanStack Query ↔ Supabase DB
                                           ↘
                                            supabase.functions.invoke → Edge Functions (AI)
```

## 🖼 Screens
Add your screenshots/GIFs here for a quick tour:

- public/screenshots/dashboard.png
- public/screenshots/transactions.png
- public/screenshots/budget.png
- public/screenshots/insights.png

Example markdown:

```md
![Dashboard](public/screenshots/dashboard.png)
```

## ⚡ Getting Started
Prerequisites:
- Node.js 18+ and npm
- Supabase project (with Edge Functions enabled)

Run locally:

```bash
# 1) Clone
git clone <YOUR_GIT_URL>
cd <YOUR_PROJECT_NAME>

# 2) Install
npm install

# 3) Configure env (.env)
#   VITE_SUPABASE_URL=...
#   VITE_SUPABASE_PUBLISHABLE_KEY=...

# 4) Start dev server
npm run dev
# Vite runs on http://localhost:8080
```

## 🔐 Environment
Create a `.env` at the repo root:

| Variable | Description |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Supabase anon/public key |

These are used in `src/integrations/supabase/client.ts`.

## 🤖 Supabase & AI Functions
Frontend calls (see `src/hooks/useAI.ts`, `src/pages/*`):
- `ai-categorize`: Suggests transaction category (confidence, rationale)
- `ai-insights`: Spending insights + budget suggestions
- `ai-predict`: Expense prediction with confidence intervals
- `ai-velocity-alerts`: Daily velocity + overspending alerts

Sources: `supabase/functions/*`. Deploy these to your Supabase project before using the app.

## 🗂 Project Structure
```
public/
  manifest.json
  sw.js
  icons...
src/
  App.tsx, main.tsx, index.css
  ai/
    budgetPlanGraph.ts
  components/
    MainLayout.tsx, ProtectedRoute.tsx, ...
    charts/BudgetProgressRing.tsx
    ui/* (shadcn components)
  contexts/
    AuthContext.tsx
  hooks/
    useAI.ts, useBudgetCategories.ts, useTransactions.ts, ...
  integrations/supabase/
    client.ts, types.ts
  pages/
    Index.tsx, Dashboard.tsx, Transactions.tsx, Budget.tsx,
    Insights.tsx, Goals.tsx, Reports.tsx, TaxCalculator.tsx,
    Profile.tsx, Settings.tsx, auth/*, onboarding/*
  utils/
    index.ts
```

Routing highlights:
- `App.tsx` defines routes (React Router v6)
- `ProtectedRoute` optionally enforces onboarding completion and redirects

## 🚢 Deployment
- Targets: Vercel, Netlify, Cloudflare Pages, or any static host
- Configure env vars at your host (VITE_*)
- Ensure Supabase Edge Functions are deployed/enabled
- PWA: `public/manifest.json` + `public/sw.js` included

## 🔒 Security
- Supabase sessions persist via `@supabase/supabase-js`
- Use HTTPS in production
- Configure RLS policies for strict per-user data isolation
- Consider rate limiting and billing guards for AI functions

## 🤝 Contributing
- Create a feature branch and open a PR
- Follow ESLint/TypeScript rules
- Keep UI accessible and responsive
- Prefer TanStack Query for server state and caching

---

Made with ❤️ for better money habits.
