# Net Worth Tracker

A free, browser-based tool for tracking your personal net worth month by month. You enter your account balances, and the site turns them into charts, a history table, and a printable report. Nothing you type ever leaves your browser.

**Live site**: [https://azqato.github.io/net-worth-tracker/](https://azqato.github.io/net-worth-tracker/)

---

## What the site offers

The site has two pages.

**The Guide** (the page you land on) is a step-by-step walkthrough written for people who have never used the tool. It covers three tasks: setting up a spreadsheet in Google Sheets for the first time, importing that spreadsheet into the tracker, and exporting your data back out again for safekeeping. Each task is broken into numbered steps with the exact buttons and menus to click. There is also a short summary of the monthly routine once you are set up.

**The Tracker** is the app itself. What you get from it:

- **A running total.** Your most recent net worth figure, the month it comes from, and how much it moved since the month before, in both dollars and percent.
- **A breakdown by category.** Four cards covering cash equivalents, taxable investments, retirement accounts, and real estate. Each shows its balance, its share of your total, and its month-over-month change.
- **A history chart.** A line chart plotting your net worth and each of the four categories across every month you have entered, so you can see the trajectory rather than a single number.
- **An allocation chart.** A doughnut chart showing how your money is split across the four categories, with the percentages printed on the legend.
- **A snapshot table.** Every month you have recorded, newest first, with the option to delete any single entry or clear everything at once.
- **Spreadsheet import and export.** Download a blank template already formatted with the right columns, fill it in wherever you like, and upload it. Export works the same way in reverse and produces a file you can re-import later or open in Google Sheets.
- **A printable report.** A one-page summary designed to stay legible on a plain black-and-white printer, with your headline figures, the history chart, and the last twelve months in a table.
- **A backup reminder.** Because your data lives only in your browser, the app nudges you to export a copy if you sit idle. It asks twice at most, then stops.

There is no account to create and nothing to install. Open the page and start typing. Your entries are saved in your own browser, which also means clearing your browser data erases them, so the export button is worth using.

---

## Who it is for

People who already keep an eye on their own finances, usually in a spreadsheet, and want to see the trend without handing their balances to a financial app. It suits anyone who updates their numbers about once a month, is comfortable with a browser and a spreadsheet, and would rather keep their data on their own machine than link a bank account to a service.

It is not an aggregator. It will not connect to your bank, track spending, or follow you across devices. You type your numbers in, or import them from a spreadsheet, and the site charts them.

---

## Current status

Live and in use. The core features are complete and working. Ongoing work is focused on polish, accessibility, and mobile layout rather than new capabilities.

---

## Where to learn more

Everything technical lives in [`/docs`](docs/): setup and local development, architecture, data models, the design system, the security posture, the roadmap, and the full version history.

| Document | Contents |
|---|---|
| [docs/PRD.md](docs/PRD.md) | Product requirements, tenets, roadmap, metrics, architecture, runbook, security, conventions |
| [docs/DESIGN.md](docs/DESIGN.md) | Color palette, typography, spacing, breakpoints, component patterns, accessibility |
| [docs/PATCHNOTES.md](docs/PATCHNOTES.md) | Full version history |
