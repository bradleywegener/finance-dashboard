# Finance Dashboard

A lightweight, single-page personal finance dashboard for tracking accounts,
transactions, category totals, weekly, fortnightly, or monthly budgets, and
recurring schedules.

Budget limits are stored as daily amounts so switching periods preserves the
same allowance. Monthly amounts use 365 ÷ 12 days, while each calendar month's
active limit is adjusted to its actual length.

The budget page also shows recurring expenses in the selected budget period.
Weekly and fortnightly schedules use exact 7- and 14-day conversions; monthly,
quarterly, and yearly schedules use a 365-day year.

## Run locally

Open `index.html` in a modern browser. The app has no build step or external
dependencies.

## GitHub Pages

Enable GitHub Pages in the repository settings and select **Deploy from a
branch**, then choose the `main` branch and `/ (root)` folder. The dashboard is
served from `index.html`.

## Data and privacy

The app stores account and transaction data in the browser's local storage for
the current site origin. It does not send entered data to a server. Data entered
on the local file or another origin does not automatically transfer to the
GitHub Pages site. Avoid entering sensitive financial information on a shared
or untrusted device, and do not commit personal data to this repository.

Use **Import / export** in the dashboard to move data between browsers. Backups
are unencrypted JSON files containing financial data; store and transfer them
securely. Importing replaces the current browser's data after confirmation.

The starter dashboard contains illustrative sample entries. Replace or delete
them in the app as needed.
