# Finance Dashboard

A lightweight, single-page personal finance dashboard for tracking accounts,
transactions, category totals, weekly, fortnightly, or monthly budgets, and
recurring schedules. It also supports editing transactions, reconciling account
balances, importing bank CSV statements, forecasting cash flow, and tracking
savings goals, shares, and ETFs.

Budget limits are stored as daily amounts so switching periods preserves the
same allowance. Monthly amounts use 365 ÷ 12 days, while each calendar month's
active limit is adjusted to its actual length.

The budget page also shows recurring expenses in the selected budget period.
Weekly and fortnightly schedules use exact 7- and 14-day conversions; monthly,
quarterly, and yearly schedules use a 365-day year.
It also compares income, expenses, and net totals by category across the
current budget period and the three preceding periods.
Manage categories from the Budgets page. You can add or rename categories;
renaming updates existing transactions, budgets, and recurring schedules.
Unused categories can be deleted, while categories still referenced by records
are protected from deletion.

## Finance tools

- Edit or remove income, expense, and transfer transactions.
- Reconcile an account against a statement balance. Any difference is recorded
  as a separate balance adjustment, not as income, expense, or budget spending.
- Import bank CSV files by selecting the date, description, signed amount, and
  optional category columns. Review the preview before importing; matching
  duplicate entries are skipped. Dates in day/month/year format are interpreted
  using the Australian locale.
- Forecast account balances for 30, 60, 90, or 180 days using future-dated
  transactions, reconciliation adjustments, and recurring schedules. Schedules
  are projected without being posted to the ledger.
- Track a savings goal against a savings account, with planned monthly
  contributions and an interest estimate based on the account's annual rate.
  Projections are estimates and do not accrue interest or change balances.
- Track ASX shares and ETFs in AUD with manually updated prices. Create an
  investment cash account, fund it with an account transfer, then record buys,
  sells, brokerage fees, and cash dividends or distributions. Purchases reduce
  investment cash without being counted as household expenses; holdings are
  included in the dashboard's total balance using the latest entered prices.
  Realized and unrealized gains use weighted-average cost tracking, and cash
  dividends or distributions are summarized separately. These figures are for
  tracking only and are not tax advice.
- Switch between light and dark mode from Settings. The theme preference is
  saved separately in the current browser and is not included in finance backups.
- Add household members and assign accounts as personal, joint, or unassigned.
  Investments inherit the owner of their investment cash account. Transfers
  from personal accounts into joint accounts appear in a current-budget-period
  contribution summary and remain transfers rather than income.

All tools run locally in the browser. The app does not synchronize data between
devices automatically; use a JSON backup to move data between browsers.
Household members are labels managed by the person using the dashboard, not
separate users or logins.

## Run locally

Open `index.html` in a modern browser. The app has no build step or external
dependencies.

## GitHub Pages

Enable GitHub Pages in the repository settings and select **Deploy from a
branch**, then choose the `main` branch and `/ (root)` folder. The dashboard is
served from `index.html`.

## Data and privacy

The app stores finance data in the browser's local storage for the current site
origin. It does not send entered data to a server. Data entered
on the local file or another origin does not automatically transfer to the
GitHub Pages site. Avoid entering sensitive financial information on a shared
or untrusted device, and do not commit personal data to this repository.

Use **Import / export** in the dashboard to move data between browsers. Backups
are unencrypted JSON files containing financial data; store and transfer them
securely. Importing replaces the current browser's data after confirmation.

The starter dashboard contains illustrative sample entries. Replace or delete
them in the app as needed.
