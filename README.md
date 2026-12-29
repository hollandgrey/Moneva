# Monéva — Product requirements & deployment guide

## Product vision
Monéva is a soft-luxury personal finance companion for people managing irregular income, allowances and everyday spending. It helps users record money, plan budgets, build savings habits and understand their financial behaviour. The first release is a local-first personal tracker, not a bank or money-transfer product.

## Target users
- Students and young adults receiving weekly or irregular allowances.
- Early-career earners learning to budget.
- People saving towards multiple goals while managing recurring expenses.

## Product principles
1. Clarity before complexity.
2. Save consistently without compromising essentials.
3. Every figure must be traceable to user-entered records.
4. No misleading claims about bank balances or actual money transfers.
5. Privacy-first: no bank credentials, PINs, OTPs or card details.

## Navigation
- Home: available spending estimate, monthly income/expenses, savings total, weekly spend, goals, category breakdown and recent activity.
- Activity: searchable/filterable transaction ledger (initially filter by type), manual income/expense entry.
- Goals: create jars, set targets, contribute and withdraw in the local ledger.
- Budget: weekly spending limit, monthly category limits and remaining amounts.
- Insights: monthly money summary, compound-interest and inflation calculators.
- Reflect: monthly money reflection prompts.
- Personal centre (opened from the profile icon): profile, currency, theme, weekly budget, JSON backup/restore and CSV export.

## MVP (included in this prototype)
- Responsive desktop/mobile interface.
- Cream, burgundy and muted-pink soft-luxury theme; light/dark modes.
- Playfair Display headings and DM Sans interface typography.
- Local transaction recording for income and expenses.
- Income categories and expense categories entered by the user.
- Cash/bank account labels; essential/non-essential labels.
- Monthly income and expense totals.
- Weekly spending total and weekly spending limit.
- Savings jars with targets, balances, contributions and withdrawals.
- Emergency Fund and Personal Savings starter jars; additional jar types are added by the user.
- Savings progress indicators.
- Monthly category spending bars.
- User-created monthly category budgets, with preset suggestions and custom budget names.
- Subscription placeholders and recurring expense concepts (full subscription management is a later release).
- Monthly reflection.
- Compound-interest and inflation calculators.
- Monthly money summary and compound-interest/inflation calculators in Insights.
- JSON backup/restore and CSV transaction export.
- Personal centre for profile preferences, theme, JSON backup/restore and CSV export.
- iPhone Home Screen icon, web app manifest and standalone display metadata.

## Future releases
### V1.1 — Planning and recurring expenses
- Full subscription manager: cadence, next renewal, annualised cost and reminders.
- Quarterly sinking funds (e.g. skincare) with contribution schedules.
- Recurring income/allowance schedule and due reminders.
- Custom category management UI.
- Carry-forward budgets and per-category weekly caps.
- Upcoming expense calendar and notification centre.

### V1.2 — Behaviour and coaching
- 24-hour purchase pause and “Do I Really Need This?” decision worksheet.
- Impulse purchase log and spending-trigger journal.
- No-spend challenges and streaks.
- Weekly money-coach summary based on the user's own records.
- Monthly financial health score with transparent, explainable inputs.
- Savings streaks, milestones and estimated goal completion dates.

### V2 — Analytics and learning
- Daily/weekly/monthly reports and trend charts.
- 90-day cash-flow forecast with assumptions and confidence caveats.
- Expanded financial literacy curriculum, dictionary, quizzes and lesson completion.
- PDF statements and richer CSV exports.
- Accessible colour themes and custom palette settings.

### V3 — Secure sync and integrations (separate project phase)
- Optional account system and encrypted cloud sync.
- Multi-device restore and server-side backup.
- Optional read-only bank data integration through a regulated provider, subject to Nigerian regulatory, security and privacy review.
- Biometric unlock where supported by a secure native wrapper; browser PIN alone is not equivalent to device biometric security.
- No custody of funds or transfers unless a properly licensed partner and compliance design are established.

## Key calculations
- Monthly income = sum of income transactions dated in the current calendar month.
- Monthly expenses = sum of expense transactions dated in the current calendar month.
- Monthly net cash flow = monthly income − monthly expenses.
- Weekly expenses = sum of expense transactions from Monday through today.
- Weekly remaining = weekly budget − weekly expenses (display zero as the spendable remainder floor; retain overspend state separately in a future release).
- Goal progress = min(goal balance ÷ target × 100, 100).
- Total savings = sum of balances in all goal jars.
- Available spending estimate = lifetime recorded income − lifetime recorded expenses − current goal balances. This is only an estimate based on manual entries and can diverge from actual bank/cash balances.
- Savings rate should be based on contributions divided by income over the same period in a production implementation. The prototype currently displays a simple estimate and should be refined before public release.
- Compound interest estimate = principal × (1 + annual rate) ^ years, assuming annual compounding and a constant rate.
- Inflation-adjusted purchasing power = present amount ÷ (1 + assumed inflation rate) ^ years.

## Core data model
### UserSettings
- userName: string
- currency: ISO currency code
- theme: light | dark
- weeklyBudget: number
- createdAt / updatedAt (future backend)

### Transaction
- id: UUID
- type: income | expense | transfer
- amount: integer minor units in production (prototype uses whole currency units)
- date: ISO date
- description: string
- category: string
- account: cash | bank | other
- kind: essential | non-essential
- notes: optional string

### SavingsGoal
- id: UUID
- name: string
- kind: emergency | personal | business | travel | other
- targetAmount: integer
- currentBalance: integer
- targetDate: optional date
- icon: optional string
- createdAt / updatedAt

### Budget
- id: UUID
- period: weekly | monthly
- category: optional category
- amount: integer
- startDate: date
- carryForward: boolean

### Subscription (future)
- id: UUID
- name: string
- amount: integer
- frequency: weekly | monthly | quarterly | annually
- nextDueDate: date
- category: string
- reminderEnabled: boolean

### Reflection
- month: YYYY-MM
- wins: string
- spendingSurprise: string
- improvement: string
- nextMonthIntention: string

### LessonProgress (future)
- lessonId: string
- completedAt: date
- quizScore: number

## Functional requirements and acceptance criteria
- Users can create, edit (future), and delete income/expense entries; totals update immediately.
- Users can create savings jars, set targets, contribute and withdraw within the recorded jar balance.
- Savings contributions cannot exceed the app's estimated available balance; the UI warns that this is a local record only.
- Weekly and monthly totals are derived from transaction dates, not hard-coded.
- Budget progress updates after expense entry.
- Theme, settings, goals, transactions and reflections persist in the current browser via localStorage.
- Users can export a JSON backup and restore a previously exported backup.
- Users can export transactions as CSV.
- The app works at mobile and desktop widths.
- No banking credentials or sensitive authentication secrets are collected.

## Important prototype limitations
- Data stays in the current browser/device. Clearing browser storage can erase it; export backups regularly.
- No user accounts, cloud sync, encryption at rest beyond browser/device protections, bank connection, automatic transfers, real balance verification, or push notifications.
- Savings jars are tracking envelopes, not actual bank accounts or locked deposits.
- The subscription list is seeded as a starting example; full management and reminders are future work.
- Currency display can be changed, but the app does not convert currencies.
- Do not treat the available balance estimate as a verified bank balance.
- Review calculations and test with sample data before relying on reports for decisions.

## Vercel deployment
This is a static site and can be deployed without a backend:
1. Extract the ZIP.
2. Create a GitHub repository and upload `index.html` and `README.md` (or upload the extracted folder).
3. In Vercel, choose Add New → Project and import the repository.
4. Framework preset: Other. Build command: leave blank. Output directory: `.` (root).
5. Deploy. Vercel will serve `index.html`.
6. Open the deployed URL on your phone and add it to your home screen if desired.
7. On iPhone, open the deployed site in Safari, tap Share → Add to Home Screen. The Monéva icon and standalone app display metadata are included.
8. Export a JSON backup before switching browsers/devices.

## Recommended next engineering steps
1. Test add income, add expense, create goal, contribute, withdraw, delete transaction and restore backup.
2. Add edit transaction and edit goal flows.
3. Implement full recurring subscriptions and sinking funds.
4. Correct savings-rate calculation to use dated savings-contribution records.
5. Add a dedicated transfer ledger so contributions/withdrawals reconcile cleanly with account cash balances.
6. Add accessibility audit, form validation, timezone-safe date handling and automated tests.
7. Only then consider authentication/cloud sync and third-party financial integrations.


## Update notes
- The default savings jars are Emergency Fund and Personal Savings only.
- Budget categories are not pre-populated; users add a preset or custom category from the Add budget picker.
- Savings contributions ask for amount and date only; no note/description is requested.
- The profile icon opens the Personal Centre on desktop and mobile.
- The Money Basics section has been removed from Insights.
