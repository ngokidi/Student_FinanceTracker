# Student Finance Tracker

A beginner-friendly personal finance app for college students. Record income and expenses, set monthly and category budgets, create savings goals, and see your progress on a dashboard and a detailed spending report.

Built as a capstone prototype for a Systems Analysis and Design course.

## Features

| Backlog item | Priority | Where it lives |
|---|---|---|
| Record income | Must Have | Add transaction → Income |
| Record expenses | Must Have | Add transaction → Expense |
| Expense categorization | Must Have | Category picker; Dashboard and Report group by category |
| Savings goal creation | Must Have | Budgets & goals → Savings goals |
| Savings progress tracking | Must Have | "Add to goal" updates the progress % right away |
| Financial dashboard | Should Have | Overview screen (Home and Dashboard merged) |
| Monthly budgets | Should Have | Budgets & goals → total and per-category budgets |
| Budget warnings | Should Have | Overview screen (amber at 80%, red when over) |
| Spending charts | Could Have | 6-month income vs. expenses; daily spending |
| Financial insights | Could Have | Spending report → Insights |

Added in the second sprint:

- **Overview screen**: Home and Dashboard merged into one screen with a month picker
- **Color**: each category has its own color, plus a five-color **theme picker** (Mint, Ocean, Berry, Sunset, Lavender)
- **Goal reasons**: an optional "Why are you saving?" note shown on each goal
- **How it works**: three first-time steps on the Overview, which can be hidden and shown again
- **AI Spending Coach** (third sprint): a card on the Overview that turns the month's category totals, budgets, goals and repeating bills into three personal tips, each showing the numbers it is based on. In the version hosted in Claude it calls Claude directly. On GitHub Pages there is no safe way to call an AI service from a public page (it would expose an API key), so the button becomes **Copy AI prompt**: it copies the full coach prompt with your month summary, ready to paste into an AI chat. The coach never sees transaction descriptions or account numbers.
- **Coach settings and memory rules** (fourth sprint): the coach remembers only three settings on this device (tip style, focus, and whether to share goal reasons). The month's numbers are sent fresh each time and never stored by the AI.
- **Responsible AI guardrails** (fifth sprint): the coach's instructions now include accuracy, scope, fairness, transparency and privacy rules; it gets a calculated "left after expenses" figure so it never mistakes money under budget for spare cash; tips are labeled as AI suggestions; and the app refuses anything that looks like an account or card number.
- **Improvement sprint** (sixth sprint): edit saved transactions; amounts must be plain dollar amounts ("1e3" is rejected); dates more than a year away need a second click to confirm; a clearer history label for large lists; and an automatic check that flags any AI tip whose "Based on" numbers don't match your data.
- **Recurring transactions**: tick "Repeats every month" for rent, bills or a paycheck

Extras: input validation with clear error messages, transaction search and filters, undo after deleting, copy-to-clipboard report, and JSON backup/restore.

## Screens (screen flow)

1. **Overview** – balance, where it went, how-it-works steps, budget warnings, stats, category bars, goal progress, recent activity, 6-month chart
2. **Add transaction** – income/expense entry form, repeating transactions, full transaction history
3. **Budgets & goals** – monthly budget, category budgets, savings goals with reasons
4. **Spending report** – category table, daily spending chart, insights, top expenses

## Data model (class diagram)

Each record is stored as a plain object:

```js
// Income
{ id, kind: "inc", amount, source, date }
// Expense
{ id, kind: "exp", amount, category, date, desc }
// SavingsGoal
{ id, kind: "goal", name, why, target, current }
// Recurring template (creates one Income/Expense per month)
{ id, kind: "rec", type: "exp" | "inc", amount, category | source, desc, day, start, active, skip }
// Budget (a feature, not a class in the diagram; category "__total" = overall monthly budget)
{ id, kind: "budget", category, amount }
```

Data is saved in the browser's `localStorage`, so it stays on the device and browser where you entered it. No bank connections, logins, or card numbers are needed.

## Run it locally

No build step and no dependencies. Download `index.html` and double-click it, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `student-finance-tracker`).
2. Upload `index.html` and `README.md` to the repository's main branch:
   - **On the website:** *Add file → Upload files*, drag both files in, and commit.
   - **Or with git:**
     ```bash
     git init
     git add index.html README.md
     git commit -m "Student Finance Tracker prototype"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/student-finance-tracker.git
     git push -u origin main
     ```
3. In the repository, go to **Settings → Pages**.
4. Under *Build and deployment*, set **Source** to *Deploy from a branch*, pick **main** and **/ (root)**, then click **Save**.
5. After a minute or two your app is live at
   `https://YOUR-USERNAME.github.io/student-finance-tracker/`

## Using the app

- The first time it opens, it shows **sample data** so you can explore. Click **Start my own tracker**, or just add your first entry, to clear the sample and begin.
- Use **Backup, restore & reset** at the bottom of the page to copy your data as JSON, restore it, or erase everything.

## Tech

A single HTML file with plain HTML, CSS, and JavaScript, plus Google Fonts (Inter, Space Grotesk). The charts are hand-drawn SVG, with no chart library.

## Future ideas

- Optional bank integration (postponed for security and privacy reasons)
- Sync across devices with a backend and user accounts
- Recurring transactions and CSV import/export
