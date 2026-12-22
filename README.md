# Fiora.1 — Fintech UI/UX Prototype

![Category](https://img.shields.io/badge/Category-Fintech%20UI%2FUX%20Prototype-0057FF)
![Type](https://img.shields.io/badge/Type-Frontend%20Development-071633)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JavaScript-12B981)

**Credit that grows with you.**

🚀 **Live demo:** [fiora-one-kohl.vercel.app](https://fiora-one-kohl.vercel.app)

Fiora.1 is a premium Indian fintech credit-management **UI/UX prototype** that explores how a credit card experience could feel clearer, calmer and more transparent — from first landing page to a fully interactive dashboard. It is a frontend-only design and development project built entirely with local sample data.

> ⚠️ **Prototype disclaimer:** Fiora.1 is a design prototype, **not a real bank, NBFC or lender**, and not a production banking application. There is no backend, no authentication, no payment gateway and no real lending or money movement. Every name, figure, card and transaction shown (including the sample user *Aarav Sharma* and the ₹1,50,000 sample credit limit) is fictional demo data. Never enter real PAN, Aadhaar, banking credentials or other sensitive financial information into this prototype.

---

## Overview

Many first-time credit users in India find credit cards confusing: limits are opaque, charges hide in fine print, spending is hard to track, and repayment feels stressful. Fiora.1 was created to prototype the opposite experience:

- **Transparent limits** — the sample limit, available credit and utilisation are always visible and explained in plain language.
- **Honest pricing** — sample terms (₹0 joining fee in the demo, sample APR, interest-free period, billing cycle, due date) are shown upfront on a flippable card, not buried.
- **Spending clarity** — category, weekly/monthly and income-vs-expenses analytics turn raw transactions into understandable insights.
- **Calmer repayments** — full, minimum, partial and custom demo bill payments update every balance consistently, so users can see exactly what a payment does.
- **Control in one tap** — freeze the card, toggle online/international use and alerts, and set separate spending limits.

### User journey

1. **Landing page** — value proposition, sample credit card hero, features, how-it-works, security and FAQ.
2. **Five-step onboarding** — Welcome → Your profile → Work & income → Finances → Review, with field-level validation and a one-click *Use sample details* fill.
3. **Credit-limit reveal** — animated count-up to the ₹1,50,000 sample limit with confetti and a flip-card showing the sample terms.
4. **Dashboard** — Overview, Analytics, Transactions and My Card, reachable either after onboarding or directly via *View dashboard*.

---

## Features

### Landing page
- Sticky navigation with smooth-scroll sections (How it works, Features, Control, Security, FAQ)
- Hero with sample navy credit card, credit-utilisation badge, December spending chart and bill-due panel
- Key statistics, feature strip, how-it-works steps, feature bento, working card-control demo toggles
- Security & trust section and FAQ accordion that clearly state the prototype status

### Onboarding (5 steps)
- Progress indicator with step labels and back/continue navigation
- Field-level validation: name, email, 10-digit mobile, city, minimum age 18, employment type, employer, minimum income, experience, EMIs, credit-score range and main purpose of credit
- *Use sample details* autofill, review screen with edit shortcuts, final confirmation
- Never requests PAN, Aadhaar, bank credentials or other sensitive data

### Credit-limit reveal
- "You're approved" moment with animated count-up to ₹1,50,000 and confetti
- Interactive card flip revealing full sample terms (limit, ₹0 demo fee, 36% sample APR on revolving credit, up to 45 days interest-free, billing cycle 21st–20th, bill due 5th of next month)

### Dashboard
- **Overview:** available credit (₹1,07,620 of ₹1,50,000), outstanding (₹42,380), utilisation (28%), bill due date, December spending, quick actions (Pay bill, Split a purchase, Statements, Card controls), recent transactions
- **Analytics:** category breakdown donut, weekly/monthly spending toggle with chart tooltips, income vs expenses, credit-utilisation chart, insights
- **Transactions:** 12 sample transactions with search, category filter chips, clear filters and a friendly empty state
- **My Card:** premium virtual card (5312 •••• •••• 4021), show/hide number, freeze/unfreeze, international/online/alert toggles, separate online/ATM/international spending-limit sliders
- **Demo bill payments:** full, minimum, preset partial and custom amounts that consistently update outstanding, available credit, utilisation, notifications and transaction history
- **Sample PDF statement:** professionally formatted A4 statement generated entirely in the browser, with the prototype disclaimer on every page
- **Local persistence:** demo state (onboarding details, card settings, spending limits, balances, transaction history) is saved in `localStorage` and survives refresh; **Reset demo** restores all original sample values. Nothing is sent to a server.

### Design & accessibility
- Navy `#071633`, electric blue `#0057FF`, white and soft blue-grey `#F6F9FF` palette with green `#12B981` accents
- Sora for headings, Manrope for body text; tabular numerals for financial figures
- Responsive desktop / tablet / mobile layouts, mobile bottom navigation, no horizontal overflow
- Visible focus states, ARIA labels on interactive controls, `prefers-reduced-motion` support

---

## Technology stack

Only technologies actually present in the source code are listed. Fiora.1 is intentionally framework-free:

| Area | Technology |
| --- | --- |
| Markup | HTML5 (single file) |
| Styling | CSS3 — custom properties (design tokens), Grid/Flexbox, media-query breakpoints, keyframe animations |
| Logic | Vanilla JavaScript (ES5-style, no framework, no build step) |
| Charts & icons | Hand-built inline SVG (bar/donut/grouped charts with tooltips, SVG icon sprite) |
| Typography | Google Fonts — Sora + Manrope (loaded from `fonts.googleapis.com`) |
| Persistence | Browser `localStorage` (demo state only) |
| PDF statement | Hand-generated PDF assembled in JavaScript and downloaded via `Blob` + `URL.createObjectURL` |
| Backend / database / auth / payments | **None** — frontend-only prototype with local sample data |

There are no npm dependencies, no bundler and no build configuration. The only external dependency at runtime is Google Fonts; if fonts cannot load, the app falls back to system sans-serif fonts and remains fully functional.

---

## Project structure

```text
fiora-1/
├── index.html          # Entire application: markup, styles and scripts
├── screenshots/        # Presentation screenshots of the actual app
│   ├── 01-landing-page.png
│   ├── 02-credit-card-hero.png
│   ├── 03-onboarding.png
│   ├── 04-credit-limit-reveal.png
│   ├── 05-dashboard-overview.png
│   ├── 06-analytics.png
│   ├── 07-transactions.png
│   └── 08-my-card.png
└── README.md           # This file
```

The application itself is a single self-contained `index.html` (landing, onboarding, reveal and dashboard are views within one page). There are no separate CSS/JS bundles or image assets — icons and charts are inline SVG.

---

## Installation

No installation or build step is required.

```bash
# Clone the repository
git clone https://github.com/tushar1o/fiora-one.git
cd fiora-1
```

## How to run locally

**Option 1 — open directly:** double-click `index.html`, or open it in any modern browser.

**Option 2 — local static server (recommended, so `localStorage` behaves exactly as in production):**

```bash
# Python 3
python3 -m http.server 8000
# then visit http://localhost:8000

# or Node.js
npx serve .
```

Then explore: check eligibility with the sample details, reveal the sample limit, open the dashboard, make a demo bill payment, refresh the page to see persistence, download the sample PDF statement, and use **Reset demo** to restore the original sample values.

### Deployment

Because the project is a single static HTML file with no build step, it can be deployed as-is to any static host (for example GitHub Pages, Netlify, Vercel or Cloudflare Pages) by publishing `index.html`. No environment variables, server configuration or database are required. An internet connection is needed only for Google Fonts; everything else works offline.

---

## Screenshots

All screenshots are captured from the actual running prototype with its original sample data.

### Landing page
![Fiora.1 landing page](screenshots/01-landing-page.png)

### Credit card hero
![Fiora.1 credit card hero section](screenshots/02-credit-card-hero.png)

### Five-step onboarding
![Fiora.1 onboarding](screenshots/03-onboarding.png)

### Credit limit reveal
![Fiora.1 credit limit reveal](screenshots/04-credit-limit-reveal.png)

### Dashboard overview
![Fiora.1 dashboard overview](screenshots/05-dashboard-overview.png)

### Spending analytics
![Fiora.1 analytics](screenshots/06-analytics.png)

### Transaction history
![Fiora.1 transactions](screenshots/07-transactions.png)

### My Card & card controls
![Fiora.1 My Card](screenshots/08-my-card.png)

---

## Why this project was created

Fiora.1 was built as a portfolio project to practise end-to-end product thinking for fintech: research-style problem framing, information architecture, a consistent design system, complex interactive states (onboarding validation, payment calculations, persistent demo state), data visualisation without chart libraries, and responsive implementation — while keeping the ethics clear that a real launch would require an RBI-licensed bank/NBFC partner, KYC, fair-lending disclosures and grievance redressal.

## Prototype disclaimer

Fiora.1 is a **fintech UI/UX prototype for portfolio and demonstration purposes only**. It is not a bank, NBFC, lender or financial institution; it does not offer credit, process payments, hold money or collect real personal/financial data. All figures, terms, people and transactions are fictional sample data. A real product of this kind in India would require an RBI-licensed lending partner and full regulatory compliance.
