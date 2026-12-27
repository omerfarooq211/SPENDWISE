# SpendWise — Smart Expense & Budget Tracker

A modern, multi-language personal expense and budget tracker built for students — split into two self-contained HTML pages (`index.html` for the landing page and `spendwise.html` for the full tracker app).

## Files
- `index.html` — Welcome landing page with an interactive monthly budget calculator and 4-language switcher (links to `spendwise.html`).
- `spendwise.html` — Main expense tracker dashboard with animated savings jar, KPI cards, budget alerts, category donut chart, search/filter history, dark/light mode, CSV export, and `localStorage` persistence.

## Features
- **4-Language Support (with RTL):** English, हिन्दी, اردو (RTL), and తెలుగు.
- **Safe-to-Spend Hero & Animated Jar:** Shows how much you can safely spend today based on your remaining monthly budget and days left in the month.
- **Budget Alerts & Analytics:** Editable monthly limit with 80% / 100% alerts, category-wise donut chart, and savings rate calculation.
- **Full Transaction Controls:** Add, edit, delete, search, filter by month/type/category, dark/light mode, and CSV export.
- **Private Local Persistence:** All data stays inside your browser (`localStorage`).

## Run Locally
Open `index.html` in any modern browser — keep `index.html` and `spendwise.html` in the same folder.

## Tech Stack
- HTML5
- CSS3 (Grid, Flexbox, CSS Custom Properties, Conic Gradient Charts, Dark/Light & RTL theming)
- Vanilla JavaScript (ES6+, `localStorage`, CSV Blob export)
