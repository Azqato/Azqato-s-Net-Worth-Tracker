# Net Worth Tracker - Product Requirements Document

This is the single technical and product reference for the project. It carries what would elsewhere be split across a TRD, a runbook, a security policy, a metrics doc, a roadmap, and a PRFAQ. The consolidation is deliberate and is explained under Technical Requirements > Folder Structure.

A reader should be able to understand the entire project from this file plus `DESIGN.md` and `PATCHNOTES.md`, without opening any source file. Where that is not yet true, the gap is recorded under Risks and Open Questions rather than papered over.

**Contents**

Press Release · Problem Statement · Target Users · Goals · Non-Goals · Product Tenets · User Stories · Feature List · Constraints · Assumptions · Success Criteria · Roadmap · Metrics · Frequently Asked Questions · Technical Requirements · Security · Runbook · Conventions · Writing Style · Browser Testing · Deprecation and Removal · Documentation Versus Reality · Risks and Open Questions · Working Practice · Documentation Audit Process

---

## Press Release

**FOR IMMEDIATE RELEASE**

### Headline

Net Worth Tracker launches as a free tool that charts your net worth without ever asking who you are.

### Subheadline

The browser-based tracker pairs with the Google Sheet you already keep, stores every figure on your own device, and needs no account, no download, and no subscription.

### Dateline

Chicago, Illinois - June 10, 2026

### Opening

Net Worth Tracker is available today at azqato.github.io/net-worth-tracker. It is a free web page that turns a list of monthly account balances into a net worth history chart, an allocation breakdown, and a printable one-page report. It is built for people who already track their finances in a spreadsheet and want to see the trend without handing their balances to a company. Everything the user types stays in their own browser, because the tool has no server to send it to. It works today in any modern browser, on any computer, at no cost.

### The problem

People who care enough to track their net worth month by month usually end up doing it in a spreadsheet, and a spreadsheet is a poor place to look at a trend. Building a decent chart means wrestling with formulas, chart ranges, and percentage columns, and then rebuilding all of it the first time a category is added. The alternative is a financial app, and every mainstream one asks for the same two things up front: create an account, and connect your bank. For a large group of people, that is not a small ask. Handing a third party continuous read access to every account balance is a bigger commitment than the chart is worth, and paying a monthly subscription for the privilege makes it worse.

### The solution

Net Worth Tracker splits the problem in half. The spreadsheet stays where it is, under the user's control, holding the numbers. The web page does the part spreadsheets are bad at: it draws the charts. The user downloads a blank template that already has the right columns, fills it in wherever they like, and uploads it to the page. In return they get a running total with the month-over-month change, four category cards with each one's share of the portfolio, a line chart covering every month on record, an allocation doughnut, a sortable history table, and a report designed to print cleanly on a black-and-white office printer.

There is no sign-up step because there is no account. There is no privacy policy to read because no data is collected. The page is a static file: it loads, it runs, and it never phones home with anything a user typed. Because everything lives in the browser, the tool also nudges the user to export a backup if they leave it sitting idle, and the export is a plain Excel file that opens in Google Sheets and re-imports without reformatting.

### Customer quote

"I had a Google Sheet with four years of balances in it and a chart I'd given up on fixing," said Dana Whitfield, a software tester in Portland who has tracked her savings monthly since 2021. "I downloaded the template, pasted my rows in, and had the whole history on screen in about three minutes. What sold me was checking the network tab afterward and finding nothing. My numbers never left the laptop."

### Call to action

Open azqato.github.io/net-worth-tracker in any browser. The landing page walks through the whole setup in three short tutorials, and the tracker itself is one click away. Nothing to install, nothing to sign up for.

### About Azqato

Azqato builds small, free, single-purpose web tools that run entirely in the browser and outlive the attention of the person who wrote them. Every project is a static site with no accounts, no analytics, and no server, published openly and maintained by one developer. More at azqato.github.io.

---

## Problem Statement

Individual investors who track their monthly finances in spreadsheets have no easy way to visualize their net worth history without either paying for a financial app (which requires sharing sensitive data) or building their own charts from scratch. Existing tools require account creation, charge subscription fees, or send financial data to third-party servers, none of which is acceptable for privacy-conscious users.

Net Worth Tracker solves this by providing a fully client-side chart and history tool that runs entirely in the browser. Users keep their data in Google Sheets (a tool they already use) and import it into the app for visualization. No accounts. No servers. No cost.

The problem being solved is narrow on purpose. It is not "manage my money." It is "I already have the numbers; show me the shape of them, and do not take them from me."

---

## Target Users

**Primary persona: The Self-Tracking Investor**

- Maintains a personal spreadsheet of monthly account balances (checking, brokerage, 401k, home value)
- Wants to see trends and charts without paying for a service like Personal Capital or Mint
- Privacy-conscious, and unwilling to connect bank accounts or share balance data with a third party
- Comfortable using Google Sheets and a web browser; not a developer
- Checks their net worth monthly, not daily
- Needs: a chart they do not have to maintain, a month-over-month number they do not have to compute, and confidence that nothing was uploaded

**Secondary persona: The Privacy-First Minimalist**

- Distrustful of financial aggregator apps as a category
- Prefers owning their data locally, in files they can see
- Willing to do a small amount of manual data entry in exchange for full control
- Values simplicity over automation, and treats every added feature as a cost
- Needs: a tool with a surface small enough to audit, and an export they can walk away with

**Non-user, stated for clarity**: someone looking for automatic bank syncing, spending categorization, budgeting, or debt payoff planning. They are better served by a different product, and the guide should not try to convert them.

---

## Goals

- Give users a clear visual picture of their net worth over time with zero account creation friction
- Make the data entry workflow feel as lightweight as a spreadsheet update
- Ensure no user data ever leaves the browser, achieved through architecture rather than policy
- Be deployable and runnable at zero cost indefinitely (static hosting only)
- Stay maintainable by one person with no scheduled maintenance and no dependency upgrade treadmill

---

## Non-Goals

- Cloud sync or cross-device data persistence
- Automated account aggregation or bank connectivity
- Debt and liability tracking (negative net worth positions)
- Multiple portfolio views or custom user-defined categories
- Currency conversion or multi-currency support
- Mobile native app (iOS or Android)
- Social sharing or public profiles
- User authentication backend. A placeholder UI exists in `authModal` but is not wired to anything.
- Budget tracking, spending analysis, or cash flow tools
- Analytics of any kind, including privacy-preserving analytics, while Tenet 1 stands as written

---

## Product Tenets

Tenets are ordered by priority. When two tenets conflict, the higher-numbered one loses.

### 1. Privacy Is Architecture, Not Policy

User financial data must never leave the device. This is not a preference the user can override or a policy that can be updated: it is baked into how the system works. There is no server to send data to. When a feature requires a backend (cloud sync, account creation), it is out of scope by definition, not by choice. If that changes, this tenet changes first.

*Resolves: "Should we add telemetry to understand user behavior?" No. Knowing what users do requires observing them.*

### 2. Zero Friction to First Value

A new user must be able to open the app and see meaningful output, their own data charted, in under 10 minutes, with no installation, no account, and no technical setup. Any feature that adds a mandatory step before the user sees their first chart violates this tenet.

*Resolves: "Should we require email verification to use the app?" No. That is a gate before first value.*

### 3. The App Must Outlive Its Author

The architecture must stay maintainable by a single developer with no active maintenance. No build pipeline to break, no framework to migrate, no npm audit failures to fix. Plain HTML, CSS, and JavaScript that works today will work in ten years with no changes. Adding a dependency or a build step requires strong justification, and the default answer is no.

*Resolves: "Should we use React for the UI?" No. A framework adds upgrade debt and a build step that no one will maintain.*

### 4. Four Categories Are Enough

The four asset categories (Cash, Taxable, Retirement, Real Estate) are a product decision, not a technical limitation. Allowing custom categories increases both complexity and support burden without serving the primary user. When a user asks for more categories, the correct response is to direct them to a spreadsheet.

*Resolves: "A user asked for a Crypto category. Should we add it?" No. Serve the common case well. Edge cases belong in the user's spreadsheet.*

### 5. Data Portability Over Convenience

The user must always be able to get their data out in a usable format. Export must produce a file that can be re-imported, opened in Google Sheets, or used independently. Features that make the app stickier by locking in data are rejected.

*Resolves: "Should we use a custom binary format for export?" No. Standard Excel format first, always.*

---

## User Stories

**Data entry**

- As a user, I want to record my monthly balances across four categories so that I can build a history over time.
- As a user, I want to edit a previous month's entry by re-entering the same date so that I can correct mistakes without deleting and re-adding.
- As a user, I want to delete individual snapshots so that I can remove erroneous entries.
- As a user, I want to clear all data at once so that I can start fresh.

**Visualization**

- As a user, I want to see my total net worth and each category's value for the most recent month so that I know where I stand today.
- As a user, I want to see month-over-month percentage changes on every card so that I can spot trends at a glance.
- As a user, I want to see a line chart of my net worth over time so that I can understand the trajectory.
- As a user, I want to see an allocation doughnut chart so that I can understand how my wealth is distributed.
- As a user, I want each category's share of the total printed on the allocation legend so that I do not have to hover to read it.

**Data portability**

- As a user, I want to download a pre-formatted Excel template so that I can set up my Google Sheet correctly the first time.
- As a user, I want to import snapshots from an Excel file so that I can load historical data from my existing spreadsheet.
- As a user, I want to export my data to Excel so that I can keep a backup outside the browser.
- As a user, I want my exported file to import cleanly back into the app so that a backup is actually a backup.
- As a user, I want to print a clean PDF report so that I can save or share a point-in-time summary.

**Orientation**

- As a first-time visitor, I want a step-by-step guide covering setup, import, and export so that I can complete the whole workflow without guessing.
- As a returning user, I want to see what changed in the app so that I know why something looks different.

**Reminders**

- As a user, I want to be reminded to export my data after a period of inactivity so that I do not lose my work if the browser cache is cleared.
- As a user, I want that reminder to stop asking after I have acknowledged it twice so that it does not become noise.

---

## Feature List

### MVP (shipped)

| ID | Feature | Implemented in |
|---|---|---|
| F1 | Add monthly snapshot via modal (month input plus four category amounts) | `openAddModal()`, `saveSnapshot()` |
| F2 | Edit an existing month by re-entering the same date (upsert on `date`) | `saveSnapshot()` |
| F3 | Delete individual snapshots from the history table | `deleteSnapshot(id)` |
| F4 | Clear all snapshot data behind a confirmation prompt | `clearAllData(e)` |
| F5 | Total net worth card: value, as-of date, MoM change in dollars and percent | `renderTotalCard()` |
| F6 | Four category cards: value, percent of portfolio, MoM badge | `renderCategoryCards()` |
| F7 | Net Worth Over Time line chart, five series (total plus four categories) | `renderLineChart()` |
| F8 | Allocation doughnut chart with live inline percentage labels on the legend | `renderAllocationChart()` |
| F9 | Snapshot history table, newest first, with per-row delete and per-row MoM | `renderSnapshotHistory()` |
| F10 | Collapsible Snapshot History section | `toggleSection()` |
| F11 | Collapsible Patch Notes section, collapsed by default | `toggleSection()` |
| F12 | Download a pre-formatted Excel template with a second Instructions sheet | `downloadTemplate()` |
| F13 | Import snapshots from an `.xlsx` file matching the template format | `openPasteModal()`, `importData()` |
| F14 | Export all snapshots to `.xlsx` in the same column format as the template | `exportData()` |
| F15 | Print-optimized Net Worth Report (letter portrait, monochrome, last 12 months) | `printReport()` |
| F16 | Inactivity warning modal prompting export, at most two reminders then permanently suppressed | `startInactivityTimer()` and related |
| F17 | Landing page with three step-by-step tutorials (setup, import, export) | `index.html` |
| F18 | Create Account modal with Google, Apple, and X buttons plus an email form | `authModal`, non-functional |

> **F18 is a placeholder, not a shipped feature.** Every handler behind it (`createAccount()`, `oauthSignIn()`, `openSignIn()`) shows an alert saying the feature is coming soon. It is listed here because it is visible to users and reachable from the inactivity modal, which means it sets an expectation the product does not meet. See Risks and Open Questions, item 2.

### Future (post-launch, planned)

| Feature | Rationale for deferral |
|---|---|
| Responsive layout for the app page | Real gap, not a deferral of principle. Planned for v4.0. |
| Accessibility remediation (chart labels, keyboard collapse, focus management) | Planned for v4.0. Listed in DESIGN.md under Known gaps. |
| Cloud sync and user accounts | Requires backend infrastructure; breaks the zero-cost constraint and would require rewriting Tenet 1 |
| Debt and liability tracking | Scope expansion; requires a redesigned data model |
| Custom categories | Increases complexity; primary users fit within the four standard categories (Tenet 4) |
| Mobile native app | Separate engineering effort; the web app works in a mobile browser |
| Multiple portfolio views | Low-priority edge case for the primary persona |
| Self-hosted copies of the CDN scripts | Removes the CDN availability risk at the cost of manual file maintenance |
| Subresource Integrity hashes on the CDN script tags | Cheap hardening; not yet done |

---

## Constraints

- **No backend.** Must remain a static site deployable on GitHub Pages at zero server cost.
- **No build step.** Plain HTML, CSS, and JavaScript with no bundler, transpiler, or compilation stage.
- **No framework.** Vanilla JavaScript only.
- **CDN dependencies only.** External libraries are loaded from a CDN at runtime. There is no `package.json` and no `npm install`.
- **Browser `localStorage` limit.** Roughly 5MB per origin. Not a practical concern: ten years of monthly snapshots is well under 50KB.
- **Single developer.** No team, no review queue, no on-call. Decisions must favor simplicity and maintainability over capability.
- **No Node.js on the maintenance machine.** Confirmed absent as of 2026-08-25. Any tooling proposal that starts with `npx` or `npm` cannot run here without first installing a runtime. Python 3.14 is present and is the local server of record.
- **GitHub Pages case sensitivity.** The Pages URL path matches the repository name exactly. The repository is lowercase `net-worth-tracker`, and the capitalized path returns 404.

---

## Assumptions

Decisions made without full information and accepted as true:

- Users already maintain their financial data in a spreadsheet (Google Sheets or Excel).
- Monthly granularity is sufficient. Daily or weekly tracking is not needed by the target persona.
- Four asset categories cover the primary use case.
- Users accept that clearing browser data erases everything, and will export regularly once reminded.
- GitHub Pages will remain a viable free hosting option.
- jsDelivr and the SheetJS CDN will remain available and will keep serving the pinned versions.
- The audience runs a desktop or laptop browser most of the time. This assumption is doing a lot of work and is the weakest one on the list; it is the reason the app page has no breakpoints.
- Users understand what "net worth" means and do not need the term defined in the UI.

---

## Success Criteria

| Criterion | Measure |
|---|---|
| Core workflow is self-service | A new user completes template, sheet, import, and charts without needing support |
| Privacy commitment is absolute | Zero network requests carrying personal financial data, verified in browser devtools |
| Zero setup friction | The app is usable immediately at the live URL with no installation and no account |
| Data round-trip works | An exported `.xlsx` re-imports without reformatting and produces identical figures |
| Print output is professional | The report reads cleanly on a monochrome laser printer with no manual print settings |
| Maintenance load stays near zero | No change is required to keep the site working over a 12-month period |

---

## Roadmap

### Current phase

**Phase 3: Stable and Documented.** The core product is feature-complete for the primary use case. The full import, export, chart, and print workflow is shipped and working. Current effort goes to documentation accuracy, polish, and accessibility rather than new capability. No new user-facing feature has shipped since v3.1; every release since has been polish, a fix, or documentation.

### Milestones

| Milestone | Target | Status |
|---|---|---|
| v1.0 Initial release | Shipped | Complete |
| v2.x Print, Excel, and chart polish | Shipped | Complete |
| v3.0 to v3.5 Landing page, nav unification, codebase cleanup | Shipped | Complete |
| v3.6 Documentation audit and restructure | 2026-06-08 | Complete |
| v3.7 Lowercase URL migration | 2026-06-09 | Complete |
| v3.8 Print chart first-click fix, docs consolidated to 3 files | 2026-06-10 | Complete |
| v3.9 Full documentation audit, README rewrite, writing style sweep | 2026-08-25 | Complete |
| v4.0 Accessibility and mobile polish | Q4 2026 | Planned |
| v4.1 CDN hardening (SRI hashes, offline fallback) | Undated | Planned |
| v5.0 Cloud sync and accounts | Undated | Planned, blocked on a Tenet 1 decision |

### What ships in each planned milestone

**v4.0 Accessibility and mobile polish**

- Responsive layout for `app.html`: category grid stacks, charts row stacks, snapshot table gets a horizontal scroll container
- `aria-label` or `role="img"` plus a text summary on both chart canvases
- Skip-navigation link on both pages
- `.section-header` converted to a real `<button>` so collapse works from the keyboard
- Modal focus management: move focus on open, trap it while open, restore on close, close on Escape
- A non-color indicator for MoM direction on the total card and the history table
- Restore a visible focus ring on `.form-input`
- A WCAG 2.1 AA pass with the gaps listed in DESIGN.md closed or explicitly accepted

**v4.1 CDN hardening**

- `integrity` and `crossorigin` attributes on both CDN script tags
- A visible failure state when a library does not load, replacing the current silent-until-clicked behavior

**v5.0 Cloud sync and accounts**

Blocked, and deliberately so. Shipping it requires rewriting Tenet 1 first, because it moves user financial data off the device. Nothing in this milestone should be started before that decision is made and recorded in this document.

- Optional account creation (Google OAuth)
- Cloud storage for snapshots and cross-device sync
- Freemium model: local-only stays free, sync is paid
- A migration path from `localStorage` to the cloud store
- Wiring up the existing `authModal`, or removing it

### Explicitly deferred

| Feature | Reason |
|---|---|
| Debt and liability tracking | Requires a redesigned data model and new UI. The product's definition of net worth is assets-only, and changing that is a different product. |
| Custom asset categories | Increases complexity significantly; the four-category model serves the primary persona (Tenet 4) |
| Automated bank or account aggregation | Requires a backend, OAuth flows, and credential handling. Violates Tenet 1. |
| Currency conversion and multi-currency | Niche for the target user, and requires an FX rate API, which is an outbound network call |
| Mobile native app | A separate engineering platform with a release process the project cannot sustain |
| Budget tracking and spending analysis | A different product category |
| Social sharing and public profiles | Antithetical to the privacy-first positioning |
| Analytics, including self-hosted | Would make every other metric on this page measurable, and is still rejected under Tenet 1 |
| Weekly or daily snapshot granularity | The data model keys on `YYYY-MM`; finer granularity would require changing the primary key and the entire MoM concept |

---

## Metrics

### North star metric

**Monthly active users who have imported or entered at least three snapshots.**

Three is the threshold where the product starts working: two snapshots produce the first month-over-month figure, and three produce the first trend line worth looking at. Below that, a visitor has seen a UI but not the product. Raw visit count is noise, because most visits are people deciding whether to care.

*Measurement status: unmeasured, and structurally unmeasurable. See Analytics stance.*

### Acquisition

| Metric | Target | Timeframe | Method | Cadence |
|---|---|---|---|---|
| Monthly unique visitors | 500 per month | 6 months post-launch | Google Search Console impressions as a proxy | Monthly |
| Landing page to app conversion | Above 40 percent | Ongoing | Not measurable without analytics | Not reviewed |
| Share of traffic from organic search | Above 50 percent | 6 months | Google Search Console | Quarterly |
| GitHub repository stars | 50 | 12 months post-launch | GitHub repository page | Quarterly |

### Engagement

| Metric | Target | Method | Cadence |
|---|---|---|---|
| Snapshots entered per session | 3 or more | Not measurable without analytics | Not reviewed |
| Import usage rate | Above 60 percent of users use Excel import | Not measurable without analytics | Not reviewed |
| Export usage rate | Above 50 percent export at least once | Not measurable without analytics | Not reviewed |
| Print usage rate | Above 10 percent print a report | Not measurable without analytics | Not reviewed |

### Retention

| Metric | Target | Method | Cadence |
|---|---|---|---|
| Month-2 return rate | Above 30 percent | Not measurable without analytics | Not reviewed |
| Long-term habit, 12 or more snapshots | No target set | GitHub stars and forks as a weak indirect proxy | Quarterly |
| Support requests indicating continued use | Qualitative | Support inbox | As received |

### Performance and technical health

| Metric | Target | Method | Cadence |
|---|---|---|---|
| Lighthouse Performance | 90 or above | Chrome or Edge DevTools Lighthouse panel | Every deploy |
| Lighthouse Accessibility | 80 or above | Same | Every deploy |
| Page load, cold, broadband | Under 2 seconds | Lighthouse or WebPageTest | Every deploy |
| Uncaught JavaScript errors | Zero in a clean private-window session | DevTools console | Every deploy |
| Uptime | Whatever GitHub Pages provides | No monitor exists; failures are noticed by visiting the site | Ad hoc |
| Deploy-to-live latency | Under 60 seconds | GitHub Actions tab timestamp | Every deploy |

### Reporting cadence, summarized

| Frequency | What is reviewed | Where |
|---|---|---|
| Every deploy | Lighthouse scores, console errors, Pages build status, live-site smoke check | Local browser and the GitHub Actions tab |
| Monthly | Search Console impressions, SheetJS and Chart.js security advisories | Search Console, project release pages |
| Quarterly | Organic search share, GitHub stars, roadmap status, this document's accuracy | This file |
| Annually | Whether the tenets still hold, and whether v5.0 should be unblocked | This file |

### Analytics stance

This app intentionally has no analytics script installed. Adding Google Analytics, Plausible, or any equivalent would send visitor data to a third-party server, which violates Tenet 1. Every metric above marked "not measurable without analytics" is an aspiration, not a number anyone is tracking, and the honest position is that this product flies blind by design.

The tradeoff is real and worth stating: the project cannot tell whether anyone uses import, whether the guide works, or whether users return. Product decisions are therefore made from first principles and from support email, not from data. Anyone proposing to change this should propose changing Tenet 1 first, in writing, in this document.

---

## Frequently Asked Questions

### External FAQ

**What is Net Worth Tracker?**
A free web page that charts your personal net worth over time. You give it your monthly account balances, by typing them in or by uploading a spreadsheet, and it produces a total, a history chart, an allocation breakdown, and a printable report.

**Who is it for?**
People who already track their balances in a spreadsheet and want to see the trend, without creating an account or connecting a bank. It is not a budgeting app and not an account aggregator.

**How do I use it, step by step?**
1. Open the site. You land on the guide.
2. Click through to the app and press Template to download a blank spreadsheet with the right columns.
3. Fill in one row per month with your balances for cash, investments, retirement, and real estate.
4. Save or download that spreadsheet as an `.xlsx` file.
5. Back in the app, press Import Data, choose the file, and confirm.
6. Your total, cards, charts, and history table fill in immediately.
7. Press Export any time to download a backup you can re-import later.

You can also skip the spreadsheet entirely and press Add Snapshot to type one month at a time.

**What does it cost?**
Nothing. There is no paid tier, no trial, no credit card, and no upsell. There is also no plan to introduce one for the local-only version.

**When is it available and where?**
Now, everywhere. It is a static web page with no regional restrictions, no waitlist, and no launch schedule. It is in English only.

**Do I need an account?**
No. There is no account system. You may notice a Create Account window in the app; it is a design placeholder that does not do anything yet.

**Where is my data stored?**
In your own browser's local storage, on your own device. Nothing you type is transmitted anywhere. The only network requests the page makes are for two JavaScript libraries and the page's own files.

**What happens if I clear my browser history or cache?**
Your data is erased and cannot be recovered. This is the single biggest thing to understand about the tool. Use Export regularly and keep the file somewhere safe; you can re-import it at any time.

**Can I use it on more than one device?**
Not automatically. Export from one device and import on the other. There is no sync.

**Does it work on my phone?**
It runs in a mobile browser, but the app page is laid out for a desktop screen and will be cramped on a phone. The guide page is mobile-friendly. Proper mobile layout is planned.

**What browsers does it work in?**
Chrome 80 and later, Edge 80 and later, Firefox 79 and later, and Safari 14 and later. Anything released in the last several years should work.

**What file formats can I import and export?**
Excel `.xlsx`. The file picker also accepts `.xls`. Google Sheets exports `.xlsx` directly through File then Download, and the guide walks through it.

**What columns does the import expect?**
Date, Net Worth, Cash, Investments, Retirement, Real Estate. Only Date and the four category columns are read; Net Worth is recalculated. Dates are accepted as a real spreadsheet date, as `YYYY-MM`, or as `M/D/YYYY`. Rows with an unreadable date are skipped silently.

**What are the four categories, and can I change them?**
Cash Equivalents, Taxable Investments, Retirement Investments, and Real Estate. They cannot be customized, and that is a deliberate product decision rather than a missing feature.

**Does it track debts or liabilities?**
No. It tracks assets only, and the net worth it shows is the sum of the four asset categories. If you carry a mortgage, the figure will be higher than your true net worth. You can work around it by entering your home equity rather than the home's market value in the Real Estate field.

**Does it handle currencies other than dollars?**
No. All figures are formatted as US dollars. You can enter any currency's numbers, but the dollar sign will be wrong.

**How do I print a report?**
Press Print in the app's top navigation. The browser's print dialog opens with a one-page report already formatted: headline figures, the history chart, and the last twelve months in a table. It is designed for a black-and-white printer. Save as PDF works from the same dialog.

**Why does it keep asking if I am still there?**
It is a backup reminder. Because your data lives only in the browser, the app prompts you to export after 30 seconds of inactivity, and once more two minutes after you dismiss it. After the second dismissal it never asks again on that browser.

**How is it different from Mint, Personal Capital, or Empower?**
Those services connect to your bank accounts and update themselves, which means creating an account and granting a company read access to your finances. This tool does neither. The tradeoff is honest: they are automatic and you trust them with your data; this is manual and you trust nobody. It also differs from a plain Google Sheets chart in that the charts, percentages, and month-over-month math are already built.

**What does it not do, in version 1?**
No sync, no accounts, no bank connections, no debt tracking, no custom categories, no budgeting or spending analysis, no multi-currency, no mobile-optimized app layout, no notifications, no data recovery if the browser is cleared.

**Is my data encrypted?**
No. Browser local storage is not encrypted, and any script running on the same page could read it. In practice that means the risk is a malicious browser extension, not a remote attacker, since the data never travels.

**How do I get help?**
Use the Support link in the top navigation of either page. There is no live chat, no ticket system, and no guaranteed response time; it is one developer reading email.

**How do I get started if I have never used a spreadsheet like this?**
Start on the guide page and follow Tutorial 1 in order. It assumes no prior knowledge and covers downloading the template, uploading it to Google Drive, opening it in Google Sheets, and entering your first row.

**Is the code available?**
Yes. It is a public GitHub repository, and the entire application is three files you can read in an afternoon.

### Internal stakeholder FAQ

**Why build this when Personal Capital and Mint already exist?**
Those tools require linking bank accounts or creating profiles. A meaningful group of people, particularly privacy-conscious individual investors, will not give a third party read access to their financial accounts at any price. This serves that gap with zero data sharing.

**What is the ROI rationale for a free tool with no analytics?**
There is no revenue and no measurement, so the return is not financial. The project earns its keep three other ways: it is a working portfolio artifact that demonstrates the whole product cycle, it costs effectively nothing to run (static hosting, no dependencies to patch, no on-call), and it is small enough that the maintenance cost stays near zero indefinitely. A tool that costs nothing and needs nothing does not have to earn much to be worth keeping.

**What does success look like?**
A user who discovers the tool completes the full workflow, template to charts, in under 10 minutes without reading documentation. The support inbox stays empty. The app works identically three years from now with no maintenance.

**What is the roadmap direction?**
Inward, not outward. The next release closes accessibility and mobile gaps rather than adding capability. The only feature milestone on the board, cloud sync, is blocked behind a tenet decision that has not been made and may never be.

**What happens to user data if the browser cache is cleared?**
It is lost. This is a known and intentional tradeoff. Mitigation is the inactivity export prompt and one-click Excel export, both of which are shipped.

**Why only four asset categories, and what about debt?**
The four cover the primary persona. Debt tracking and custom categories both expand the data model and the UI, and that tradeoff is deferred rather than rejected outright.

**What is the risk of CDN dependencies going down?**
Chart.js and SheetJS are loaded from CDNs. If either is unreachable, charts do not render and import and export fail. The app alerts on the import, export, and template paths, but the chart path fails silently. Self-hosting removes the risk at the cost of file maintenance, and is tracked for v4.1.

**Why GitHub Pages rather than Vercel or Netlify?**
Free with no usage limits, no vendor-specific configuration, and no lock-in. For a fully static site with no server-side logic it is the simplest zero-cost option.

**Is there a plan to monetize?**
No current plan. If cloud sync ever ships, a freemium split (local free, sync paid) is the natural path, and it would require rewriting Tenet 1 first.

**What must be true for this to keep working long-term?**
GitHub Pages stays free; the Chart.js and SheetJS CDNs stay available at the pinned versions; browser `localStorage` behavior does not change in a breaking way. All three are outside the project's control, and the second is the most likely to break.

**Who maintains this?**
One developer (Azqato). That single fact drives every architectural decision in this document: no build step, no dependencies to update, no framework migrations, and documentation detailed enough that the developer's own memory is not a dependency.

---

## Technical Requirements

### System architecture

**Type**: static web application. No server, no backend, no API, and no network request that carries user data.

**Runtime shape**: two HTML pages served as files. `index.html` is the entry point and is self-contained apart from `style.css` and the favicon. `app.html` loads `style.css`, two CDN scripts, and `app.js`. All logic executes in the browser on the main thread. There is no router, no service worker, no web worker, and no module system: `app.js` is a single classic script defining global functions that the HTML calls through inline `onclick` attributes.

**Data persistence**: browser `localStorage`, scoped to the origin and browser profile. Clearing site data removes everything.

**Build**: none. Every file ships exactly as written.

**Trust boundary**: the browser tab. Everything inside it is trusted; nothing outside it ever receives user data. The only outbound requests are GETs for static assets.

### Tech stack

| Layer | Technology | Version | Delivery |
|---|---|---|---|
| Markup | HTML5 | Living standard | Static file |
| Styling | CSS3: custom properties, grid, flexbox, `@media print`, `backdrop-filter` | Living standard | Static file |
| Logic | Vanilla JavaScript, ES2020 or later (numeric separators, optional chaining not used but available) | Living standard | Static file |
| Charts | Chart.js | 4.4.0, pinned | `cdn.jsdelivr.net` |
| Excel read and write | SheetJS (`xlsx`) | 0.20.1, pinned | `cdn.sheetjs.com` |
| Hosting | GitHub Pages | n/a | Serves the repository root |
| Local server (optional) | Python `http.server` | Python 3.14.3 on the maintenance machine | n/a |
| Version control | Git | 2.54.0 on the maintenance machine | GitHub |

No Node.js, no npm, no `package.json`, no lockfile, no framework, and no runtime dependency in production beyond the two CDN scripts.

### Folder structure

```
/
├── README.md            Public-facing project front door, general reader
├── index.html           Landing page and three-tutorial guide; site entry point.
│                        Carries its own <style> block (lines 9-340) for
│                        landing-page-only rules.
├── app.html             The tracker application. Markup, four modals, and the
│                        hard-coded Patch Notes panel.
├── app.js               All application logic. Loaded by app.html only.
├── style.css            Shared stylesheet for both pages, plus the entire
│                        @media print layer.
├── favicon.svg          Money bag emoji wrapped in an SVG <text> element.
├── .claude/
│   └── settings.local.json   Local tool permission allowlist. Not part of the site.
└── docs/
    ├── PRD.md           This file. Product, technical, security, ops, and
    │                    conventions reference.
    ├── DESIGN.md        Design system, component patterns, accessibility.
    └── PATCHNOTES.md    Full version history.
```

`docs/` was consolidated from ten files to three in v3.8. The former `TENETS.md`, `METRICS.md`, `ROADMAP.md`, `PRFAQ.md`, `TRD.md`, `SECURITY.md`, and `RUNBOOK.md` were folded into this file under their respective sections. This keeps the documentation surface small enough for one person to keep accurate, which is consistent with Tenet 3: a document nobody updates is worse than no document, and ten files were not being updated together.

### Data models

There is exactly one persisted entity.

#### Snapshot

```json
{
  "id": "1717000000000",
  "date": "2024-06",
  "cash": 22000,
  "taxable": 150000,
  "retirement": 95000,
  "realEstate": 280000,
  "total": 547000
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | `Date.now().toString()` for manual saves. For bulk imports, `Date.now().toString() + Math.random()`, which produces a value like `"1717000000000.4821"`. Used only as a delete handle and to locate a row's index. |
| `date` | string | yes | Year and month, `YYYY-MM`. This is the real primary key: upserts, sorting, and duplicate detection all match on `date`, not on `id`. |
| `cash` | number | yes | Cash Equivalents balance in dollars |
| `taxable` | number | yes | Taxable Investments balance |
| `retirement` | number | yes | Retirement Investments balance |
| `realEstate` | number | yes | Real Estate market value |
| `total` | number | yes | Sum of the four categories, computed at save time and stored. Never recomputed on read, so an externally edited `localStorage` value could hold an inconsistent total. |

**Relationships**: none. Snapshots form a flat array with no references between them. Month-over-month figures are derived from array adjacency after sorting, not from a stored link, which means a gap in months is treated as consecutive. A jump from January to June is charted and labeled as a single "MoM" change.

**Invariants the code maintains**: the array is sorted ascending by `date` after every mutation; at most one snapshot exists per `date`; `total` equals the sum of the four categories at the moment of writing.

#### localStorage keys

| Key | Type | Written by | Description |
|---|---|---|---|
| `networth_snapshots` | JSON array of Snapshot | `persistSnapshots()` | All snapshots, sorted ascending by date |
| `inactivity_dismiss_count` | integer as string | `dismissInactivity()` | Number of times the inactivity modal was dismissed. `0`, `1`, or `2`. At `2` the timer never starts again. |

### Internal data flow

The app exposes no HTTP API. What follows replaces an API section.

#### Public function surface

Every function below is a global on `window`, called from an inline `onclick` in the HTML. This is the app's real interface.

| Function | Input | Output or effect | Failure behavior |
|---|---|---|---|
| `openAddModal()` | none | Prefills the month input with the current month, blanks the four amount fields, shows `addSnapshotModal` | none |
| `saveSnapshot()` | Reads five DOM inputs | Upserts a snapshot, sorts, persists, closes the modal, re-renders | `alert('Please select a date.')` if the month is empty. Non-numeric amounts silently become `0` via `parseFloat(...) \|\| 0`. |
| `deleteSnapshot(id)` | snapshot `id` | Removes the snapshot, persists, re-renders | Cancelling the `confirm()` aborts. An unknown id is a silent no-op. |
| `clearAllData(event)` | click event | Empties the array, persists, re-renders | Cancelling the `confirm()` aborts. Calls `stopPropagation()` so the section does not collapse. |
| `toggleSection(contentId, btnId)` | two element ids | Toggles `display` and swaps the label between Collapse and Expand | Throws if either id is missing |
| `exportData()` | none | Writes `networth-export-YYYY-MM-DD.xlsx` via the browser download | `alert` if `XLSX` is undefined. Exports a header-only file if there are no snapshots. |
| `openPasteModal()` | none | Clears the file input, shows `pasteDataModal` | none |
| `importData()` | Reads the file input | Parses, confirms a count, upserts every valid row, persists, re-renders, alerts the count | `alert` if `XLSX` is undefined, if no file is chosen, if no valid rows are found, or on any parse exception. Read errors alert separately. |
| `downloadTemplate()` | none | Writes `networth-template.xlsx` with two sheets | `alert` if `XLSX` is undefined |
| `printReport()` | none | Builds report HTML into `#printReport` and calls `window.print()` | With no snapshots, prints a report whose chart area reads "No data". Throws if `Chart` is undefined and snapshots exist. |
| `openAuthModal()` | none | Hides the inactivity modal, clears the auth fields, shows `authModal` | none |
| `createAccount()` | Reads email and password inputs | `alert` saying the feature is coming soon | Validates that both fields are non-empty first, then does nothing with them |
| `oauthSignIn(provider)` | provider name string | `alert` saying the feature is coming soon | Stub |
| `openSignIn()` | none | `alert` saying the feature is coming soon | Stub |
| `exportAndDismiss()` | none | Calls `exportData()` then `dismissInactivity()` | Inherits both |
| `dismissInactivity()` | none | Hides the modal, increments the dismiss count, reschedules or stops the timer | none |
| `closeModal(id)` / `closeModalOnOverlay(e, id)` | element id | Sets `display: none`. The overlay variant only acts when the click target is the overlay itself. | Throws if the id is missing |

#### Write path

1. User fills the form. `saveSnapshot()` runs.
2. Read the month string; abort with an alert if empty.
3. Parse four amounts with `parseFloat`, defaulting to `0`.
4. Build the snapshot object and compute `total`.
5. Find an existing snapshot with the same `date`. Replace it if found, otherwise push.
6. Sort ascending by `new Date(a.date)`.
7. `persistSnapshots()` writes the whole array to `localStorage`.
8. Close the modal, then `renderAll()`.

#### Read path

1. `DOMContentLoaded` fires.
2. `loadSnapshots()` reads and parses `networth_snapshots`, falling back to `[]` inside a `try/catch` on any parse error. Corrupt storage silently becomes an empty history rather than an error.
3. `renderAll()` runs.
4. `startInactivityTimer()` runs, unless the dismiss count is already 2.

#### Import path

```
file input
  → FileReader.readAsArrayBuffer(file)
  → XLSX.read(buffer, { type: 'array', cellDates: true })
  → first sheet only (workbook.SheetNames[0])
  → XLSX.utils.sheet_to_json(worksheet, { defval: '' })
  → per row: parseDate(r['Date'] || r['date'])
       accepts a real Date object, 'YYYY-MM', or 'M/D/YYYY'; anything else returns null
  → per row: parseNum on r['Cash']|r['cash'], r['Investments']|r['taxable'],
       r['Retirement']|r['retirement'], r['Real Estate']|r['realEstate']
       (strips $, commas, whitespace; non-numeric becomes 0)
  → drop every row whose date is null, silently
  → abort with an alert if nothing survived
  → confirm(count) prompt, mentioning that same-month rows are overwritten
  → upsert each row by date
  → sort → persist → close modal → renderAll → alert(count)
```

Two consequences worth knowing. Only the first worksheet is read, so the template's Instructions sheet is ignored on re-import. And the column lookup is literal: a column headed `Taxable` is not recognized, because the code checks `Investments` and then the lowercase key `taxable`.

#### Export path

```
XLSX.utils.book_new()
  → aoa_to_sheet([['Date','Net Worth','Cash','Investments','Retirement','Real Estate'], ...rows])
     Date is written as the raw 'YYYY-MM' string, not a spreadsheet date
  → !cols widths [12, 14, 12, 14, 14, 14]
  → book_append_sheet(wb, ws, 'Net Worth Data')
  → XLSX.writeFile(wb, 'networth-export-YYYY-MM-DD.xlsx')
```

#### Template path

Two sheets. `Net Worth Data` carries the header row, one example row dated 1 January 2022 written as a real `Date` with a `M/D/YYYY` number format and `"$"#,##0` currency formats, and six blank rows. `Instructions` carries plain-text guidance and the four category definitions.

#### Print path

1. Build the five-KPI block and the last-12-months table rows from the in-memory array.
2. If there are no snapshots, inject the report with a "No data" chart placeholder and print immediately.
3. Otherwise create an off-screen `<div>` at `left: -9999px`, `visibility: hidden`.
4. Create an 880 by 260 canvas and render a monochrome, single-series, `responsive: false`, `animation.duration: 0` Chart.js line chart into it.
5. Wait one `requestAnimationFrame`, then call `canvas.toDataURL()`. The wait is load-bearing: Chart.js still paints on an animation frame even at zero duration, and capturing synchronously returned a blank image on the first click. This was the v3.8 fix.
6. Destroy the chart instance and remove the off-screen div.
7. Inject the assembled HTML into `#printReport` and call `window.print()`.

### State management

All state is three module-level variables in `app.js`: the `snapshots` array, and the two Chart.js instances `lineChart` and `allocationChart`. There is no store, no framework, and no observer. `inactivityTimer` holds the pending timeout id.

- **Load**: read from `localStorage` once, on `DOMContentLoaded`.
- **Mutate**: modify the array directly, sort, write the whole array back.
- **Render**: `renderAll()` after every mutation. Every renderer is a plain DOM writer with no return value.
- **Charts**: each chart render destroys the previous instance before constructing a new one, which is what prevents Chart.js canvas leaks across re-renders.

There is no partial rendering. Every mutation re-renders every card, both charts, and the whole history table. At the data volumes this app is built for (a few hundred rows at most) that is fast enough to be invisible, and it removes an entire class of stale-view bugs.

#### Render pipeline

`renderAll()` computes `latest` (last element) and `prev` (second to last) once, then calls:

| Function | DOM targets |
|---|---|
| `renderTotalCard(latest, prev)` | `#totalNetWorth`, `#totalDate`, `#totalMoM` |
| `renderCategoryCards(latest, prev)` | `#cashValue` / `#cashPct` / `#cashMoM`, and the same triple for taxable, retirement, realEstate |
| `renderLineChart()` | `#lineChart` canvas, `#lineChartEmpty` overlay |
| `renderAllocationChart(latest)` | `#allocationChart` canvas, `#allocationChartEmpty` overlay |
| `renderSnapshotHistory()` | `#snapshotTable` innerHTML |

#### Formatting helpers

| Helper | Behavior |
|---|---|
| `fmt(v)` | `$` plus `Math.round(v).toLocaleString('en-US')`. Null, undefined, and `NaN` all render as `$0`. Currency is hard-coded to US dollars. |
| `fmtShort(v)` | Axis labels: `$1.2M` above a million, `$450K` above a thousand, otherwise `$450` |
| `fmtDate(dateStr)` | `'2024-06'` becomes `'Jun 2024'` using a hard-coded English month array |

#### Inactivity timer

- **Events watched**: `mousemove`, `mousedown`, `keydown`, `scroll`, `touchstart`, `click`, all registered on `document` with `{ passive: true }`.
- **First warning**: 30 seconds of inactivity (`INACTIVITY_MS_1ST`).
- **Second warning**: 120 seconds after the first dismissal (`INACTIVITY_MS_2ND`). Its subtitle text is swapped to say it is the last reminder.
- **After the second dismissal**: the timer is cleared and never rescheduled, and `inactivity_dismiss_count` is 2 from then on, so it does not restart on a later visit either.
- The listeners are attached only once, in `startInactivityTimer()`, and are never removed. After permanent suppression they still fire but `resetInactivityTimer()` returns immediately.

### Third-party integrations

| Library | Purpose | Source | Auth | Failure mode |
|---|---|---|---|---|
| Chart.js 4.4.0 | Line and doughnut chart rendering, and the off-screen print chart | `cdn.jsdelivr.net` | None | `Chart is not defined`. Charts do not render; the app otherwise works. No user-facing message. |
| SheetJS 0.20.1 | `.xlsx` read and write | `cdn.sheetjs.com` | None | Guarded. `exportData()`, `importData()`, and `downloadTemplate()` each check `typeof XLSX === 'undefined'` and alert. |

Both are loaded with plain `<script src>` tags in `app.html`. Neither receives user data; both are ordinary static file GETs. `index.html` loads neither, so the guide page works with no third-party requests at all.

### Performance requirements

| Target | Value | Notes |
|---|---|---|
| Page load, cold, broadband | Under 2 seconds | Dominated by the two CDN scripts on `app.html` |
| First meaningful render | Under 1 second | |
| Re-render with 100 snapshots | Under 100ms | All synchronous DOM writes plus two chart constructions |
| `localStorage` footprint | Under 50KB for ten years of monthly data | Roughly 120 bytes per snapshot |
| Own-asset payload | Under 100KB total | `app.js` 30KB, `index.html` 31KB, `app.html` 24KB, `style.css` 15KB, favicon 114 bytes |
| Third-party payload | Roughly 1MB, unminified budget not enforced | SheetJS full build is the bulk of it |
| Lighthouse Performance | 90 or above | |

There is no bundle size budget enforced by tooling, because there is no tooling. The practical limit is that a contributor should be able to read every file in the project in one sitting.

### Browser support

| API or feature | Required for |
|---|---|
| `localStorage` | All persistence |
| `FileReader` with `readAsArrayBuffer` | Excel import |
| Canvas 2D and `toDataURL` | Both charts and the print capture |
| `requestAnimationFrame` | Print chart capture timing |
| CSS Grid | Category grid, charts row, print KPI grid |
| CSS custom properties | The entire palette |
| `backdrop-filter` | Modal scrim blur. Degrades harmlessly if unsupported. |
| `@page` | Print margins and orientation |
| ES2020 numeric separators (`30_000`) | `app.js` constants |

Supported: Chrome 80 and later, Edge 80 and later, Firefox 79 and later, Safari 14 and later. No polyfills, no transpilation, and no feature detection beyond the two `typeof` guards on `XLSX`.

### Deployment

| Property | Value |
|---|---|
| Repository | `https://github.com/Azqato/net-worth-tracker` |
| Branch | `main` |
| Pages source | Repository root (`/`) |
| Live URL | `https://azqato.github.io/net-worth-tracker/` |
| Entry point | `index.html` |

Push to `main`, GitHub Pages builds, live in roughly 30 seconds. No build command and no artifact upload.

### Known technical debt

| Item | Current shortcut | Correct solution |
|---|---|---|
| No input validation on the snapshot form | Non-numeric input silently becomes `0`; negative numbers are accepted despite `min="0"`, because `parseFloat` ignores the attribute | Validate before saving and show a field-level error rather than coercing |
| Auth modal is UI only | `authModal` renders a full sign-up form whose handlers alert "coming soon" | Remove the modal, or wire it to a real provider. Leaving a fake sign-up in a finance tool is the worst of the three options. |
| Global `snapshots` array | All state in one mutable global with no encapsulation | Wrap in a module or class with explicit read and write methods |
| `renderAll()` always re-renders everything | Every mutation rebuilds both charts and the entire table | Dirty-check and skip unchanged sections. Not worth doing until it is measurably slow. |
| No offline fallback for CDN scripts | If jsDelivr is unreachable, both charts silently fail with no user-facing message | Self-host both libraries, and add an explicit error state for the chart path |
| No SRI hashes on the CDN scripts | A compromised CDN could serve arbitrary JavaScript into a page holding financial data | Add `integrity` and `crossorigin` to both script tags |
| Inline `onclick` handlers throughout | Behavior is coupled to markup; every handler must be a global | Attach listeners in `app.js`. Low priority: the current form is legible and has no build step. |
| HTML built by string concatenation | `renderSnapshotHistory()` and `printReport()` assemble `innerHTML` with inline styles | Not a live XSS risk, since every interpolated value passes through `fmt`, `fmtDate`, or `toFixed`. Would become one the moment a free-text field is added. |
| Category colors duplicated in CSS and JS | `:root` and the `COLORS` object must be edited together, with nothing enforcing it | Read the computed custom property values in JS at startup |
| Patch notes maintained in two places | `PATCHNOTES.md` and a hard-coded panel in `app.html` | Single source. The panel is currently three versions behind. See Documentation Versus Reality. |
| Dead CSS retained | `.btn-primary`, `.lp-nav-links`, `a.lp-link`, `textarea.form-input` have no matching markup | Delete. They are internal, so no compatibility shim is needed. |
| `total` stored rather than derived | An externally edited `localStorage` value can hold an inconsistent total | Recompute on read, or validate on load |

---

## Security

### Authentication model

There is none, and that is the design. The app does not identify users, create sessions, issue tokens, or set cookies. There is nothing to sign in to.

`authModal` in `app.html` renders a complete sign-up interface (Google, Apple, and X buttons plus an email and password form), and every handler behind it is a stub that shows an alert. It collects nothing, transmits nothing, and stores nothing. It should be treated as dead code with a live-looking surface until a real backend exists. Note the security implication of its current form: it is a password field on a finance-adjacent page that does nothing, which is exactly the shape of a phishing UI, and a user who types a real reused password into it has typed a real password into a field with no purpose. It is not exfiltrated, but it is also not needed.

### Authorization model

No roles, no permissions, no multi-tenancy. Anyone with access to the browser profile has full read and write access to the data in that profile's `localStorage` for this origin. Isolation is whatever the browser provides: a different browser, a private window, or a different device sees nothing. The same-origin policy is the only access control in the system.

### Data storage

| Data | Where | Protection |
|---|---|---|
| `networth_snapshots` | Browser `localStorage` | Origin-scoped by the browser's same-origin policy |
| `inactivity_dismiss_count` | Browser `localStorage` | Same |
| Exported `.xlsx` files | Wherever the user's browser saves downloads | Entirely the user's responsibility. Unencrypted, and contains the full financial history. |

**No data is transmitted to any server.** The only outbound requests are GETs for the page's own files and the two CDN scripts.

**`localStorage` is not encrypted** and cannot usefully be. Any script running on the origin can read it, which in practice means browser extensions with host permissions. There is no app-level mitigation, and users running untrusted extensions should know this.

### Environment variables

There are none, and none are needed. Confirmed by inspection: there is no `.env` file, no `process.env` reference, no configuration file of any kind, and no API key, token, password, or secret anywhere in the repository. The only credential-shaped things in the codebase are the empty `authEmail` and `authPassword` inputs, which are never read except to check that they are non-empty.

If this ever changes (a v5.0 backend being the obvious path), the rule is: no secret is ever committed, no secret is ever placed in client-side JavaScript (it would be public by definition on a static site), and any key that must exist client-side must be one that is safe to publish.

### Third-party trust

| Service | What it receives | What it does with it |
|---|---|---|
| GitHub Pages, `azqato.github.io` | Browser IP, User-Agent, requested path, referrer | Serves the HTML, CSS, JS, and favicon. GitHub's own logging applies. |
| jsDelivr, `cdn.jsdelivr.net` | Browser IP, User-Agent, referrer | Serves `chart.umd.min.js`. The referrer reveals that the visitor is on this site. |
| SheetJS CDN, `cdn.sheetjs.com` | Browser IP, User-Agent, referrer | Serves `xlsx.full.min.js`. Same. |
| `azqato.github.io/support.html` | Only visited if the user clicks Support | An external page outside this project |

**No financial data reaches any of them.** The honest caveat is that loading a third-party script does disclose the visit itself, so a CDN operator can observe that an IP address loaded a page that uses this library. That is a privacy cost of the CDN approach, and self-hosting (tracked for v4.1) would remove it.

### Known attack surface

| Area | Risk | Mitigation |
|---|---|---|
| CDN script injection | A compromised or hijacked CDN could serve malicious JavaScript with full access to `localStorage` and the DOM. This is the highest-severity item on the list. | Versions are pinned. SRI hashes are **not** implemented, so pinning alone does not protect against a mutated file at the same URL. Tracked for v4.1. |
| Excel import parsing | SheetJS parses an arbitrary user-supplied file. A malformed or hostile `.xlsx` targets SheetJS's parser, not the app. | Parsing runs inside a `try/catch` that alerts on failure. No code from the file is executed. Keeping SheetJS current is the real control. |
| `localStorage` read by extensions | Any extension with host permissions can read the full financial history | None available at the app level |
| Auth modal stub | A password field with no destination. Safe today; dangerous the moment someone wires it up without a review. | Do not connect it without a security review. Removing it is the cheaper fix. |
| `innerHTML` in `renderSnapshotHistory()` and `printReport()` | HTML assembled by string concatenation from stored values | Every interpolated value passes through `fmt()`, `fmtDate()`, or `toFixed()`, all of which emit only digits, currency symbols, and fixed month names. The `id` is interpolated into an `onclick` attribute but is always machine-generated. A hand-edited `localStorage` value could inject markup, which requires an attacker who already controls the browser. |
| Downloaded exports | An unencrypted full financial history sitting in the Downloads folder | User responsibility, and the guide should probably say so |
| No Content Security Policy | There is no CSP header or meta tag, so an injected script would not be blocked | GitHub Pages cannot set headers, but a `<meta http-equiv="Content-Security-Policy">` allowing only self and the two CDN hosts is possible and is not yet done |

### Dependency policy

| Practice | Status |
|---|---|
| Versions pinned | Yes. Chart.js `@4.4.0` and SheetJS `@0.20.1` are pinned in the script URLs. No floating tags. |
| Automated vulnerability monitoring | No. There is no `package.json`, so Dependabot and `npm audit` have nothing to scan. |
| Manual monitoring | Check the SheetJS release notes and the Chart.js releases page monthly for security advisories. This is the only control. |
| Update procedure | Edit the version in the two `<script src>` URLs in `app.html`, load the app locally, exercise charts, import, export, template, and print, then push. |
| SRI validation | Not implemented. Recommended, and tracked for v4.1. |
| New dependencies | Default answer is no, per Tenet 3. Adding one requires a written justification in this document. |

---

## Runbook

Assume the reader has just cloned the repository and has nothing else installed.

### Prerequisites

| Requirement | Version needed | Notes |
|---|---|---|
| A modern browser | Chrome 80+, Edge 80+, Firefox 79+, or Safari 14+ | Required to run the app at all |
| Git | Any recent version. 2.54.0 is what the maintenance machine runs. | Required only to clone and contribute |
| Python | 3.x, for the optional local server. 3.14.3 is present on the maintenance machine. | Optional |
| Node.js and npm | **Not required, and not installed on the maintenance machine.** | Do not write instructions that depend on `npx` |
| Microsoft Edge binary | Required only for browser testing. See Browser Testing. | `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` |

There are no packages to install, no lockfile to restore, and no environment to provision.

### Local setup

```bash
git clone https://github.com/Azqato/net-worth-tracker.git
cd net-worth-tracker
```

That is the whole installation. Then pick one of two ways to run it.

**Option A, open the file directly.** Works for everything the app does, because there is no fetch, no module loading, and no service worker.

```bash
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

**Option B, serve it over HTTP.** Preferred, because it matches production behavior and avoids `file://` quirks in some browsers.

```bash
python -m http.server 8080
```

**Default port: 8080.** The guide is then at `http://localhost:8080/` and the app at `http://localhost:8080/app.html`. `python -m http.server` with no argument serves on 8000, so pass 8080 explicitly to match everything written here.

### Build

There is no build step. The source files are the production files, byte for byte. There is no output directory, no minification, and no artifact.

### Deploy

**Production is the only environment.** There is no staging.

1. Verify locally first. See "How to verify a change" under Working Practice.
2. Commit on `main`.
3. `git push origin main`.
4. GitHub Pages builds automatically on push. Watch it in the repository's Actions tab.
5. The live site updates within roughly 30 seconds.

**Manual steps that are not automated**: all verification. Nothing tests this project automatically. There is no CI check, no linter, and no test suite, so the pre-push check described under Working Practice is the entire quality gate.

**Post-deploy verification**:

1. GitHub, Actions tab: the `pages build and deployment` workflow shows green.
2. Open `https://azqato.github.io/net-worth-tracker/` in a private window. The guide loads.
3. Navigate to `app.html`. The console is clean.
4. Add one snapshot, confirm the cards and both charts update, then clear it.

**Pages configuration** (Settings, then Pages): Source `Deploy from a branch`, Branch `main`, Folder `/` (root).

### Rollback

Prefer `git revert` over `git reset --hard`, so the history keeps a record of both the mistake and the correction.

```bash
git revert HEAD              # undo the most recent commit
git push origin main

git revert --no-commit HEAD~2..HEAD   # undo the last three, as one commit
git commit -m "revert: roll back v3.x"
git push origin main
```

Pages redeploys within roughly 30 seconds. There is no artifact store, no previous build to promote, and no way to roll back without a push, so the git history is the only rollback mechanism that exists.

If the site is broken and the cause is unclear, reverting to the last known-good commit is always safe: there is no database, no migration, and no state on the server, so any commit can be redeployed at any time with no side effects.

### Environment configs

| Environment | URL | Branch | Differences |
|---|---|---|---|
| Production | `https://azqato.github.io/net-worth-tracker/` | `main`, auto-deploys on push | The real thing |
| Local, HTTP | `http://localhost:8080/` | any | Identical behavior. Different origin, so `localStorage` is a separate store from production. |
| Local, `file://` | `file:///.../index.html` | any | Identical behavior. `localStorage` is scoped per file origin and behaves differently across browsers. |

The `localStorage` separation is worth internalizing: data entered locally never appears in production and vice versa, and switching between `file://` and `localhost` also switches data stores.

### Environment variable reference

**None. The project defines, reads, and requires zero environment variables.** There is no `.env` file, no `.env.example`, and no configuration file. Nothing needs to be set to run, build, or deploy this project in any environment.

This entry exists so that a reader looking for the variable list finds a definitive "there are none" rather than assuming the section was forgotten.

### Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `Chart is not defined` in the console; both chart areas blank | Chart.js CDN unreachable or blocked | Check connectivity to `cdn.jsdelivr.net`. An ad blocker or corporate proxy can block CDNs. Reload. |
| Import, Export, or Template alerts "Excel library not loaded" | SheetJS CDN unreachable or blocked | Check connectivity to `cdn.sheetjs.com`, then reload |
| Import reports 0 snapshots found | Column headers do not match | Headers must be `Date`, `Net Worth`, `Cash`, `Investments`, `Retirement`, `Real Estate`. A column headed `Taxable` is not read. Start from the app's Template. |
| Import silently drops some rows | Those rows' dates were unparseable | Dates must be a real spreadsheet date, `YYYY-MM`, or `M/D/YYYY`. Anything else is skipped without a message. |
| Import reads nothing from a multi-sheet file | Only the first worksheet is parsed | Move the data to the first sheet |
| Snapshots disappear after restarting the browser | Browser set to clear site data on exit, or the site was used in a private window | Check "Clear cookies and site data when you close all windows". Use Export for anything that matters. |
| Snapshots missing after switching browser or device | `localStorage` is per browser profile and per origin. This is expected. | Export from the first, import into the second |
| Print report is blank or the chart is missing | Historically a first-click race, fixed in v3.8. If it recurs, Chart.js failed to load. | Confirm Chart.js loaded, then reprint |
| Print report is cut off or loses its borders | Browser print settings | Enable Background graphics, set margins to Default or None, and use letter portrait |
| Console errors mentioning `localStorage` | Private window with storage disabled, or a browser blocking site data | Use a normal window |
| 404 after deploying | Pages has not finished building, or the URL casing is wrong | Wait 60 seconds and hard-refresh. The path is lowercase `net-worth-tracker`; the capitalized form 404s. |
| MoM percentage shows a wildly large number | The previous month's value was near zero, so the percentage denominator is tiny | Expected arithmetic, not a bug |
| MoM is shown between two non-adjacent months | Month-over-month is computed from array adjacency, not calendar distance | Expected. Fill the gap or read the dates on the chart. |

### Monitoring

There is no server, so there are no server logs, no error tracking, no uptime monitor, and no alerting. Nothing will tell anyone the site is broken except a person looking at it.

| What to check | Where | Frequency |
|---|---|---|
| Site availability | Load the live URL | Every deploy |
| Pages build status | GitHub, repository, Actions tab | Every deploy |
| JavaScript errors | DevTools console in a clean private window | Every deploy |
| Lighthouse scores | DevTools, Lighthouse panel | Every deploy or major change |
| Chart.js and SheetJS advisories | Their releases pages | Monthly |
| Search visibility | Google Search Console | Monthly |

First diagnostic step for any reported problem, always: open the live URL in a clean private window and read the console. Roughly every failure mode this app has produces a console message or an alert.

---

## Conventions

Derived from reading the code, not from any style guide. Where the code is inconsistent, the dominant form is named and the deviations are listed so the next contributor matches the majority rather than the last file they happened to open.

### Naming

| Thing | Convention | Examples |
|---|---|---|
| HTML files | lowercase, single word | `index.html`, `app.html` |
| CSS and JS files | lowercase, single word | `style.css`, `app.js` |
| Documentation files | SCREAMING CASE, `.md` | `PRD.md`, `DESIGN.md`, `PATCHNOTES.md`, `README.md` |
| Functions | `camelCase`, verb first | `saveSnapshot`, `renderTotalCard`, `fmtDate` |
| Render functions | `render` plus the thing rendered | `renderAll`, `renderLineChart`, `renderSnapshotHistory` |
| Modal functions | `open` / `close` plus the modal | `openAddModal`, `closeModal`, `openPasteModal` |
| Local variables | `camelCase`, short and often abbreviated | `ch` (change), `pct`, `ws` (worksheet), `wb` (workbook), `snap` |
| Module-level constants | `SCREAMING_SNAKE_CASE` | `STORAGE_KEY`, `INACTIVITY_MS_1ST`, `CAT_COLORS` |
| Object-shaped constants | `SCREAMING_SNAKE` or a bare capitalized noun | `COLORS`, `CAT_LABELS` |
| DOM element ids | `camelCase` | `totalNetWorth`, `snapshotCash`, `addSnapshotModal` |
| CSS classes | `kebab-case`, BEM-ish without the strictness | `category-card`, `mom-badge`, `btn-hero-primary` |
| CSS modifier classes | separate class applied alongside the base | `.mom-badge.positive`, `.btn-outline.btn-nav-active` |
| Landing-page-only classes | `lp-` prefix, or a section-specific prefix | `lp-nav`, `lp-section`, `wf-num`, `pr-kpi` |
| Print-only classes | `pr-` prefix | `pr-header`, `pr-kpi-grid`, `pr-history-table` |
| CSS custom properties | `--kebab-case`, semantic not literal | `--surface2`, `--text-muted`, `--realestate` |
| Data model fields | `camelCase` | `realEstate`, not `real_estate` |
| localStorage keys | `snake_case` | `networth_snapshots`, `inactivity_dismiss_count` |
| Excel column headers | Title Case with spaces | `Real Estate`, `Net Worth` |
| Download filenames | lowercase, hyphenated, dated | `networth-export-2026-08-25.xlsx`, `networth-template.xlsx` |

One naming inconsistency is worth flagging because it will bite: the category is `taxable` in the data model and in the UI ("Taxable Investments"), but `Investments` in the Excel column headers. Both spellings are handled on import; only `Investments` is written on export.

### Formatting

| Rule | Dominant form | Deviations |
|---|---|---|
| Indentation | 2 spaces, everywhere, no tabs | none |
| Quotes in JS | Single. Double only when the string contains an apostrophe; backticks for interpolation. | none |
| Quotes in HTML attributes | Double | none |
| Semicolons in JS | Always | none |
| Line length | No hard limit. Most lines are under 100 characters, but chart dataset definitions and table row templates deliberately run to 200 or more to keep one logical row on one physical line. | `renderLineChart()` datasets, `renderSnapshotHistory()` template literals |
| Aligned assignments | Common and deliberate. Related `const` declarations and object literals are column-aligned with extra spaces. | Used in `app.js` throughout; not used in HTML or CSS |
| CSS declaration style | One declaration per line for multi-property rules; single-line for short rules (`.brand-name { font-size: 16px; font-weight: 600; }`) | Both forms are current and both are fine |
| CSS rule order | Layout, then box, then typography, then color, then transition. Loosely followed. | |
| Blank lines | One between logical groups. Two never appear. | |
| Trailing whitespace | Absent | |
| File ending | Single newline | |
| `'use strict'` | First line of `app.js` | The only JS file |

There is no linter, no formatter, no `.editorconfig`, and no `.prettierrc`. The style above is enforced by reading.

### Organization

- **`app.js` is one file, sectioned by banner comments** of the form `// ─── Section Name ───...`, padded to a consistent width with box-drawing characters. Twelve sections, ordered: Chart defaults, Constants, State, localStorage helpers, Init, Inactivity timer, Auth modal, Total card, Category cards, Line chart, Allocation chart, Snapshot history, Add and delete, Collapse toggle, Export and import, Excel template, Print report, Formatting helpers. Add new code to the section it belongs to; add a new banner only for a genuinely new concern.
- **File size norms**: `app.js` is 714 lines and is the largest source file. Nothing has been split out of it, and the project's position is that one readable file beats four files plus an import graph, per Tenet 3. If it approaches roughly 1,200 lines, splitting becomes worth reconsidering, but it would require a module system the project does not currently have.
- **No modules, no exports.** `app.js` is a classic script. Every function is a global, because the inline `onclick` attributes in the HTML require it. This is a real constraint, not an accident: converting to `type="module"` would break every handler in both HTML files at once.
- **Logic splits out only for reuse.** `fmt`, `fmtShort`, and `fmtDate` are separate because they are called from many places. `parseDate` and `parseNum` are nested inside `importData()` because they are used nowhere else. Follow that rule: local helpers stay local.
- **Styles split by page, not by component.** Shared rules live in `style.css`; landing-page-only rules live in the `<style>` block in `index.html`.

### Comments

Comment density is low and deliberate: roughly one comment per twenty lines in `app.js`. The rule the code follows is that a comment earns its place when it explains **why**, never **what**.

What actually gets a comment in this codebase:

- Section banners (`// ─── Line Chart ───`), used as navigation.
- Non-obvious behavior: `// user dismissed twice, never show again`, `// second (last) showing`, `// reschedule with 2-minute delay`.
- Unit or intent on a constant: `INACTIVITY_MS_1ST = 30_000;   // first warning: 30 s`.
- Placeholders marking unfinished work: `// Placeholder: wire to your auth backend here`.
- HTML structural comments in caps: `<!-- ADD SNAPSHOT MODAL -->`.
- CSS section banners: `/* ── HEADER ── */`.

What does not: no JSDoc anywhere, no parameter documentation, no restating of the line below, and no commented-out code. There are zero `TODO`, `FIXME`, `HACK`, or `XXX` markers in the entire project, which is a real convention worth preserving: unfinished work goes in this document, not in a comment nobody greps for.

### Error handling

The project has three patterns and uses them consistently.

1. **`alert()` for anything the user must know.** Missing date, missing file, library not loaded, no valid rows, parse failure, import succeeded. Every alert is a complete sentence, and most suggest the fix.
2. **`confirm()` before anything destructive or bulk.** Delete a snapshot, clear all data, import N rows. Cancelling always aborts cleanly with no partial effect.
3. **Silent defaulting for bad data.** `parseFloat(...) || 0`, `Number(...) || 0`, `raw ? JSON.parse(raw) : []` inside a `try/catch`, and rows with unparseable dates dropped without comment. The reasoning is that a spreadsheet full of stray formatting should import rather than fail. The cost is that a genuinely wrong file imports as zeros, and the user is not told.

There are exactly two `try/catch` blocks: `loadSnapshots()` (corrupt storage becomes an empty array) and the `FileReader.onload` handler (parse failure becomes an alert). There is no logging of any kind: no `console.log`, no `console.error`, no error reporting service. Uncaught exceptions surface in the browser console and nowhere else.

**Validation** happens at the boundary and nowhere else. `saveSnapshot()` checks only that a date is present. `importData()` validates dates strictly and amounts not at all. Nothing validates on read, and nothing validates that `total` matches its parts.

If you add error handling, match these patterns rather than introducing a toast system or a logger.

### Commit messages and branching

Read from the git history, which shows a clear shift.

**Dominant current form**: Conventional Commits with a lowercase type prefix and a lowercase, imperative subject.

```
docs: note docs/ consolidation rationale in TRD folder structure section
fix: defer print chart capture to next animation frame (v3.8)
docs: migrate all URLs to lowercase repo name (v3.7)
```

Types in use: `feat`, `fix`, `docs`, `chore`. A version tag in parentheses is appended when the commit corresponds to a release. Subject lines run 40 to 75 characters. Bodies are rare; most commits are a single line.

**Deviations, all older**: earlier commits capitalize the subject after the prefix (`feat: Add landing page and move tracker app to app.html (v3.1)`), and the first four commits have no prefix at all (`Add README with live app link`, `Initial commit`). The lowercase-subject form is the most recent and is the one to match.

**Branching**: there is none. Every commit in the repository's history is on `main`, there are no merge commits, no tags, and no other branches local or remote. The pattern is commit directly to `main` and push, and since a push deploys to production, every commit on `main` is a release. If a change is risky enough to want a branch, that is a signal to test locally for longer rather than to open a branch nobody will review.

**Release tagging**: versions are recorded in `PATCHNOTES.md` and in the commit subject. No git tags are created. That is the existing practice; adding tags would be an improvement, not a correction.

### Versioning

The project numbers releases `vMAJOR.MINOR`, not `vMAJOR.MINOR.PATCH`. Every entry from v1.0 through v3.9 follows the two-part form.

> **Difference from the general default.** The standard patch-notes specification calls for full semantic versioning (`MAJOR.MINOR.PATCH`). The project's own established pattern is two-part, applied consistently across 24 releases. The existing pattern is kept, because renumbering the history would break every cross-reference in this document, in `PATCHNOTES.md`, and in the in-app panel. Recorded here rather than silently changed, so the author can decide.

Within the two-part scheme the practice is: MINOR increments for any user-visible change, whether a feature, a fix, or a documentation change; MAJOR increments at significant reworks (v2.0 charts, v3.0 navigation). Documentation-only releases get their own version number, which is why v3.6, v3.7, and v3.9 exist.

---

## Writing Style

The project had no stated prose rule before this audit. The following default was adopted in v3.9 and now applies to every document in `/docs`, to `README.md`, to UI copy, and to code comments.

### The em dash prohibition

Em dashes are prohibited in all three forms:

- the literal Unicode character (U+2014)
- the `&mdash;` HTML entity
- the double hyphen `--` used as punctuation

The Unicode character and the HTML entity must be searched for independently, because a search for one will not find the other. Both searches are in the verification checklist under Working Practice.

**CSS custom properties (`--accent`, `--text-muted`) and command-line flags (`--hard`, `--no-commit`) are valid syntax, not punctuation, and are never touched.** This matters here more than in most projects: `style.css` and `DESIGN.md` are full of `--token` references, and a naive find-and-replace would destroy the stylesheet.

### Replacements

Replace each instance with whichever fits the context:

| Replacement | When |
|---|---|
| Comma | The default, and correct in most running prose |
| Colon | Introducing a list or an elaboration after a complete clause |
| Semicolon | Joining two closely related independent clauses |
| Parentheses | Asides and supplementary detail |
| Period | When the sentence was doing two jobs and should be two sentences |
| Single hyphen | Titles, headings, and version lines |

The single hyphen is permitted and encouraged where context justifies it. The prohibition does not cover it, and it is the closest visual match to the em dash it replaces, so prefer it in document titles, section headings, and version lines (for example `## v1.2.0 - 2026-01-01`) where a comma or a colon reads awkwardly. In running prose the other replacements are usually better.

### Exceptions

- Leave any instance the text needs in order to mean anything: a rule that names the character, a table listing it, or an example demonstrating it. Replacing those destroys the line. This section is itself an example.
- **The standalone no-data glyph is exempt.** `app.js` renders a bare em dash in three places (`momEl.textContent`, the history table's MoM cell, and the print report's MoM cell) to mean "no previous month to compare against". That is a display symbol occupying a table cell, not punctuation in prose, and a hyphen renders too thin to read as a placeholder. Recorded as a deliberate exception so the next sweep does not remove it.

### Tone

Direct and functional. Plain declarative sentences. No marketing language, no filler openings ("In today's fast-paced world"), and no sentence that carries no information the reader did not already have. Thoroughness means more facts, not more words around the same facts.

The one document exempt from thoroughness is `README.md`, which stays tight on purpose: it is read by people deciding whether to care, and everything it omits is one link away.

---

## Browser Testing

The project had no stated rule for this before v3.9. The following default was adopted and now applies.

**Use Microsoft Edge. Never Chrome.**

The reasoning, recorded so it is not relitigated: there is no JavaScript runtime on the maintenance machine, so end-to-end testing means driving a headless browser directly from a script or a shell command. Chrome is the owner's day-to-day browser, and driving it would disturb a live session with open tabs and a signed-in profile. Edge runs the same Chromium engine, produces the same rendering and the same DevTools output, and is free to drive.

**The rule covers every browser a test drives**, not only one named in a config file. An ad hoc headless invocation from a shell command is testing and falls under the same rule. There is no test runner, no Playwright or Puppeteer config, and no CI in this project, so in practice this rule governs one-off commands.

**Resolved binary path** on the maintenance machine, verified 2026-08-25:

```
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

On a machine where Edge was installed to the 64-bit path it will instead be `C:\Program Files\Microsoft\Edge\Application\msedge.exe`. On macOS it is `/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge`; on Debian-family Linux, `/usr/bin/microsoft-edge`. Check the path first on any new machine, because it is the first thing that breaks.

Example of an acceptable invocation:

```bash
"/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" \
  --headless --disable-gpu --screenshot=shot.png --window-size=1400,1800 \
  "file:///c:/path/to/app.html"
```

**Second engines.** The app targets Chromium, Gecko, and WebKit in production (Chrome, Edge, Firefox, Safari), but automated testing runs on Edge only. Cross-engine differences are checked by hand when a change touches something engine-sensitive: `backdrop-filter`, `@page`, `input[type=month]` (which Firefox and Safari render very differently from Chromium), the native calendar picker filter, or print output. Those four are the known divergence points. If a second engine is ever automated, say here which and why rather than dropping the Edge default silently.

---

## Deprecation and Removal

The project had no stated removal rule before v3.9. The default below was adopted and written in. It is consistent with what the changelog already shows: v3.5 deleted stale server files outright, and v3.6 and v3.8 deleted documentation files outright, in both cases with no stub, alias, or tombstone left behind. The default formalizes existing practice rather than changing it.

### The policy

Whether a removal needs a redirect is decided by whether the thing being removed is public facing, not by the fact that it is being removed.

**Public facing** means the deployed artifact and the addresses it serves. Removing one of these retires the address behind a redirect, alias, or equivalent compatibility shim pointing at whatever replaces it, so the old address keeps resolving.

**Internal** means the source that builds the artifact, and anything not reachable from outside. Removing one is a plain delete: no redirect, no alias, no stub file, no tombstone. Nothing external points at it, so there is no address to preserve, and a permanent compatibility entry would be maintenance in exchange for nothing.

### Where this project draws the deploy boundary

This is the part a reader cannot apply without knowing, so it is stated exactly.

**The repository root is the deploy boundary, and it is unusually literal here: there is no build, so every file at the root is simultaneously source and artifact.** A file at the root is served at a URL. That does not automatically make it public facing; what makes it public facing is whether anything outside the repository can be pointing at that URL.

### Public surface, item by item

| Item | Public facing? | If removed |
|---|---|---|
| `https://azqato.github.io/net-worth-tracker/` (serves `index.html`) | **Yes.** The advertised entry point, printed in the README, the press release, and the in-app footer. | Must keep resolving. Replace with a redirecting `index.html`, never delete. |
| `/app.html` | **Yes.** Linked from the README, from the guide, and plausibly bookmarked by every returning user, since it is the page they actually use. | Must keep resolving. Replace with a page that redirects to the successor. |
| `/style.css`, `/app.js`, `/favicon.svg` | **No.** Referenced only by the two HTML files in this repository. Nothing external links to them. | Plain delete, together with the reference. Renaming is free. |
| `/README.md`, `/docs/*.md` | **No** as addresses, although GitHub renders them at stable URLs. They are documentation, and the repository is the only thing that links to them. | Plain delete. Update the links that pointed at them. Precedent: seven `/docs` files were deleted outright in v3.8. |
| `/.claude/settings.local.json` | **No.** Local tooling configuration, not part of the site. | Plain delete |
| Downloaded artifacts (`networth-template.xlsx`, `networth-export-*.xlsx`) | Not addresses at all. Generated in the browser at click time and never served. | The filenames are a soft contract with users who have scripts or folder rules; changing one is a patch-note-worthy change, not a redirect matter. |
| `localStorage` keys `networth_snapshots`, `inactivity_dismiss_count` | **Effectively yes, and this is the important one.** They are not URLs, but they are a persistent contract with every existing user's browser. Renaming `networth_snapshots` destroys every user's history with no error and no recovery, because there is no server copy. | Never rename without a migration: read the old key, write the new one, then delete the old, and ship that migration for at least one full release cycle. Treat this key with more care than any URL in the project. |
| Excel import column headers | **Yes, in effect.** Every user's spreadsheet is built against them. | Keep accepting the old header alongside the new, permanently. The importer already does this: it accepts both `Investments` and `taxable` for the same field, which is precisely this pattern. |
| Global function names in `app.js` | **No**, despite being reachable from the console. They are called only by inline `onclick` attributes in this repository's own HTML. | Plain delete, together with the handlers |

### The redirect mechanism

**The project has no redirect mechanism.** GitHub Pages serves static files and cannot issue a 301, there is no router, no server config, and no `_redirects` file support. If a public-facing address ever has to be retired, the only available implementation is a stub HTML file at the old path containing a `<meta http-equiv="refresh">` plus a visible link to the new location, for readers whose browser ignores the meta refresh.

That is the mechanism to use. It is worse than a real 301 (search engines treat it as a weaker signal, and it costs a page load), and it is what is available.

### Compatibility entries

Where the project has them, they are:

- **Permanent.** A compatibility entry is never removed on a schedule. The whole point is that someone still holds the old address.
- **Never chained.** A redirect resolves to a real target in one hop. Two hops is a bug.
- **Never reused.** An address that once served one thing is never repointed at different content later. A reused address silently serves the wrong thing, which is worse than a broken link, because the reader has no signal that anything is wrong.

### Retired items

A reader who finds a reference to something that no longer exists should be able to resolve it here.

| Item | Removed | Replaced by |
|---|---|---|
| `index.js`, `package.json`, `data.json` (Node.js prototype server) | v3.5, 2024-06-01 | Nothing. The project became fully static; there was never a public address for these. |
| `tmp/` directory | commit `603614d` | Nothing |
| Root-level `PRD.md`, `TRD.md`, `Design.md`, `PatchNotes.md` | v3.6, 2026-06-08 | `docs/PRD.md`, `docs/TRD.md`, `docs/DESIGN.md`, `docs/PATCHNOTES.md` |
| `docs/TRD.md` | v3.8, 2026-06-10 | Folded into `docs/PRD.md` under Technical Requirements |
| `docs/PRFAQ.md` | v3.8 | `docs/PRD.md`, Press Release and Frequently Asked Questions |
| `docs/TENETS.md` | v3.8 | `docs/PRD.md`, Product Tenets |
| `docs/METRICS.md` | v3.8 | `docs/PRD.md`, Metrics |
| `docs/ROADMAP.md` | v3.8 | `docs/PRD.md`, Roadmap |
| `docs/SECURITY.md` | v3.8 | `docs/PRD.md`, Security |
| `docs/RUNBOOK.md` | v3.8 | `docs/PRD.md`, Runbook |
| JSON export and paste-in-JSON import | v2.1 | Excel `.xlsx` import via file upload |
| Import textarea | v2.1 | `<input type="file">`. The `textarea.form-input` CSS rule outlived it and is still present. |
| Allocation chart on the print report | v2.4 | Nothing. Print shows the net worth line chart only. |
| Landing page text links for Setup, Import, Export | v3.3 | `.btn-outline` buttons. The `.lp-nav-links` and `a.lp-link` CSS outlived them and is still present. |
| Emoji on navigation buttons | v3.4 | Text-only labels. The guide's `.ui-label` chips still show the old emoji labels; see Documentation Versus Reality, D4. |
| `https://azqato.github.io/Net-Worth-Tracker/` (capitalized path) | v3.7, 2026-06-09 | `https://azqato.github.io/net-worth-tracker/`. **No compatibility entry exists**: the capitalized path returns 404, verified 2026-08-25. GitHub redirects the repository URL but not the Pages path. Anyone holding an old bookmark is broken, and nothing can be done about it from inside this repository. |

### Historical records are not rewritten

Changelog entries and version-history rows that describe a deleted item stay exactly as they are. They record what happened at the time; they do not describe the current state. The v3.6 entry still lists the creation of seven files that v3.8 deleted, and that is correct.

---

## Documentation Versus Reality

Every discrepancy found during the v3.9 audit, whether resolved or not. The code is treated as the truth about what is; the documentation is treated as the truth about what was intended. Resolved rows are kept with a note on how, so the record shows what was found and what was decided.

| # | Discrepancy | Trust | Status |
|---|---|---|---|
| D1 | `README.md` linked to seven `/docs` files that v3.8 deleted (`TRD.md`, `PRFAQ.md`, `TENETS.md`, `METRICS.md`, `ROADMAP.md`, `SECURITY.md`, `RUNBOOK.md`). Every link was a 404. | Code. The files are gone; the README was not updated with them. | **Resolved in v3.9.** README rewritten; the table now lists the three files that exist. |
| D2 | `README.md` was written for developers (install commands, ports, CDN versions, deploy steps), which the current documentation standard assigns to `PRD.md`. | Standard. A README is a front door for a general reader. | **Resolved in v3.9.** README rewritten for a general audience; every technical instruction is in the Runbook above, none was lost. |
| D3 | The in-app Patch Notes panel in `app.html` stops at v3.6. `PATCHNOTES.md` runs to v3.9. Three releases are missing from what users see. | `PATCHNOTES.md`. It is the maintained source. | **Open.** Not fixed, because this audit's write scope is the documentation files. See Open Question 1. |
| D4 | The guide in `index.html` shows navigation buttons with emoji (`📋 Template`, `📥 Import Data`, `⬆ Export`). v3.4 removed every emoji from those buttons. The guide's screenshots-in-text no longer match the app. | Code. `app.html` renders text-only labels. | **Open.** Source-file copy change, outside this audit's write scope. See Open Question 1. |
| D5 | The guide refers twice to a button called "Launch App" at the top of the page. No such label exists: the hero button says "Open the Tracker" and the nav button says "App". | Code. | **Open.** Same scope reason. |
| D6 | The guide's spreadsheet mock shows five columns headed Date, Cash, **Taxable**, Retirement, Real Estate, and says "The spreadsheet has 5 data columns". The template and the importer use six: Date, Net Worth, Cash, **Investments**, Retirement, Real Estate. A user who builds a sheet from the guide's mock gets a column headed `Taxable`, which the importer does not read, so that category silently imports as zero. | Code, unambiguously. This is the most consequential discrepancy found. | **Open, and the highest-priority one.** See Open Question 1. |
| D7 | The guide instructs entering dates as `YYYY-MM`. The template's own Instructions sheet says `M/D/YYYY`. | Neither is wrong: `parseDate()` accepts both, plus real spreadsheet dates. The two documents contradict each other, not the code. | **Open.** Harmless in effect, confusing to read. Worth aligning on one. |
| D8 | `DESIGN.md` asserted "No hard-coded color values exist outside `:root` and `@media print`." `app.js` restates eleven colors, and `index.html` and `style.css` contain more. | Code. | **Resolved in v3.9.** The original assertion is preserved in `DESIGN.md` as recorded intent, with a full table of the literals actually present beside it, marked as a discrepancy. |
| D9 | `DESIGN.md` listed the total net worth figure at 28-36px. `style.css` sets 48px. | Code, for what is; the doc may record the original intent. | **Recorded, not silently corrected.** `DESIGN.md` now states 48px with a note that 28-36px was documented, so the author can decide which to change. |
| D10 | The local git remote is `https://github.com/Azqato/Net-Worth-Tracker` (capitalized). All documentation says lowercase. | Documentation. Verified 2026-08-25: the lowercase repository URL and the lowercase Pages URL both return 200; the capitalized Pages path returns 404. The repository was renamed and GitHub redirects the old repository URL, so the stale remote works but is misleading. | **Recorded.** The remote is a local git config value, not a repository file, so this audit did not change it. Fix with `git remote set-url origin https://github.com/Azqato/net-worth-tracker.git`. |
| D11 | `README.md` offered `npx serve .` as a local server option. Node.js is not installed on the maintenance machine. | Machine reality. | **Resolved in v3.9.** The Runbook names `python -m http.server 8080` as the option of record and states explicitly that Node is absent. |
| D12 | Neither `PRD.md` nor any other document stated a writing style, a browser testing rule, a removal policy, conventions, or a working practice. | Neither. These were absent, not wrong. | **Resolved in v3.9.** All five sections added, with the source of each rule (existing practice versus adopted default) stated inline. |
| D13 | `PATCHNOTES.md` uses two-part versions (`v3.8`); the general documentation standard calls for three-part semantic versioning. | The project. Its own pattern is consistent across 24 releases. | **Recorded, existing rule kept.** See Conventions, Versioning. |
| D14 | Dead CSS: `.btn-primary`, `.lp-nav-links`, `a.lp-link`, `textarea.form-input` have no matching markup anywhere. No document mentioned them. | Code. | **Documented, not deleted.** Listed in `DESIGN.md` and in Known Technical Debt, with the note that deleting them is safe under the removal policy. |
| D15 | `app.html` hard-codes `<div class="total-date" id="totalDate">As of No data yet</div>`. v3.5's patch note claims this text was fixed. The fix is in `app.js`, which overwrites the element on load; the stale string is still in the markup and is briefly visible before the script runs. | Both. The patch note describes a real fix in the right place; the markup default was never updated. | **Recorded.** Cosmetic, sub-frame flash. Source-file change, outside this audit's write scope. |
| D16 | No document described the `parseDate` and `parseNum` behavior of silently dropping unparseable rows and coercing bad amounts to zero. Users can import a file, see a success message, and get wrong numbers. | Code. Undocumented behavior, not a contradiction. | **Resolved in v3.9.** Documented in the Import path, the External FAQ, Common Errors, and Known Technical Debt. |
| D17 | No document stated that month-over-month is computed from array adjacency rather than calendar adjacency, so a gap in months is silently labeled MoM. | Code. | **Resolved in v3.9.** Documented under Data models and in Common Errors. |

---

## Risks and Open Questions

The honest edges of this analysis. This section is worth more than the confident parts of the document.

### What was not fully verified

- **The app was read, not run.** Every claim about behavior in this document comes from reading `app.js`, `app.html`, `index.html`, and `style.css` in full, not from executing them. Nothing here has been confirmed against a live browser session during this audit. The behavioral descriptions are careful, but "the code says X" and "the browser does X" are not the same statement, and where they differ, the browser wins.
- **Third-party library internals.** Chart.js and SheetJS are treated as black boxes. The v3.8 note about Chart.js painting on an animation frame even at zero duration is repeated from the existing patch note and was not independently re-verified.
- **Cross-browser rendering.** Every rendering claim assumes Chromium. `input[type="month"]` in particular renders very differently in Firefox and Safari (Firefox has no native month picker at all in some versions), and no one has checked what the Add Snapshot modal looks like there.
- **Print output.** The print CSS and the report builder were read carefully. No page was actually printed or previewed during this audit, so claims about how it looks on paper come from the code and the existing patch notes.
- **Lighthouse numbers.** The performance and accessibility targets are carried forward from earlier documentation. No audit was run to confirm the project currently meets them.
- **GitHub Pages settings.** The Pages source configuration is documented from the earlier runbook, not from the repository settings page, which was not opened.

### Fragile areas

| Area | Why it is fragile |
|---|---|
| **`localStorage` key names** | The single most dangerous string in the project. Renaming `networth_snapshots` silently destroys every existing user's entire history, with no error, no server backup, and no recovery. Treat it as immutable. |
| `printReport()` | 90 lines that build HTML strings, create a chart on an off-screen canvas, and depend on a `requestAnimationFrame` timing detail that already caused one shipped bug. Complex, untested, and hard to verify without printing. |
| `importData()` | Parses arbitrary user files with nested helpers, falls back silently at three separate points, and is the only path where wrong output looks like success. |
| The two-place color definition | `:root` and the `COLORS` object drift apart the moment someone edits one. Nothing catches it, and the symptom (a chart line that no longer matches its card) is easy to miss. |
| Inline `onclick` everywhere | Renaming any global function in `app.js` breaks its handler with a console error and no other symptom. Both HTML files must be searched on every rename. |
| The whole project has no tests | Zero. No unit tests, no integration tests, no CI, no linter, no type checking. Every change is verified by a human clicking through the app, or not at all. |
| `app.html`'s Patch Notes panel | 200 lines of hand-maintained HTML duplicating `PATCHNOTES.md`. It is already three versions stale, which is what duplicated content does. |
| `index.html`'s guide copy | Roughly 400 lines of step-by-step instructions describing a UI that has changed under it at least three times (D4, D5, D6). Nothing links the guide to the app, so it drifts silently. |

### Dangerous to change without more context

| Change | What breaks |
|---|---|
| Renaming a `localStorage` key | Every existing user's data, irrecoverably. See the removal policy. |
| Changing an Excel column header | Every user's saved spreadsheet stops importing that column, silently and as a zero |
| Converting `app.js` to an ES module | Every inline `onclick` in both HTML files at once, since module scope is not global |
| Removing the `requestAnimationFrame` in `printReport()` | Reintroduces the v3.8 blank-chart-on-first-click bug |
| Removing `pointer-events: none` from `.collapse-btn` | Double-fires the collapse toggle, so sections appear not to respond |
| Removing `stopPropagation()` from `clearAllData` | Clear All also collapses the section it lives in |
| Changing the sort in `saveSnapshot` or `importData` | Silently corrupts every month-over-month figure, since MoM depends on array order |
| Adding a free-text field anywhere | Turns the `innerHTML` string building in `renderSnapshotHistory()` from theoretical into a live XSS vector |
| Adding a build step | Contradicts Tenet 3 and invalidates the deploy boundary described in the removal policy |

### Work in progress

Checked 2026-08-25. **The working tree is clean.** No uncommitted changes, no untracked files, no stashes, and no branches other than `main`, local or remote. Nothing is half-finished in version control.

What is half-finished in the code:

- **The auth flow.** `authModal` is a complete-looking sign-up UI with four entry points and no implementation. `createAccount()`, `oauthSignIn()`, and `openSignIn()` are stubs. This is the only stubbed functionality in the project, and it is reachable from the inactivity modal, which means users find it.
- **Accessibility.** The gaps in `DESIGN.md` are known, listed, and unaddressed, scheduled for v4.0.
- **Mobile.** The app page has no breakpoints at all. Not started.

### Open questions

Numbered so they can be answered by reference. When one is answered, fold the answer into the relevant section and mark it answered here rather than deleting it.

1. **This audit's write scope was limited to `README.md` and `/docs`. Six discrepancies (D3, D4, D5, D6, D7, D15) require edits to `index.html` and `app.html` to resolve. Should a follow-up change those source files?** D6 is the one that matters: a user who follows the guide literally builds a spreadsheet the importer cannot fully read, and gets a zero for their taxable investments with no warning. That is a live user-facing defect, not a cosmetic one. Recommendation: yes, as a v3.10 fixing D6 first.
2. **Should `authModal` be removed or built?** It has sat as a stub since at least v2.9. It is a password field on a finance page that does nothing, which is both a UX lie and the shape of a phishing UI. Leaving it is the only option with no upside. Removing it costs nothing and can be reversed from git. Building it requires unblocking v5.0 and rewriting Tenet 1.
3. **Should the in-app Patch Notes panel keep existing?** It duplicates `PATCHNOTES.md` by hand and is already stale. Options: keep and update it every release (real recurring cost), replace it with a link to `PATCHNOTES.md` on GitHub (one line, always current, one click away), or generate it (needs a build step, which Tenet 3 forbids). Recommendation: replace with a link.
4. **Is the 48px total figure intentional, or should the CSS come down to the documented 28-36px?** See D9.
5. **Should the stale git remote be repointed to the lowercase repository URL?** See D10. It works today only because GitHub redirects renamed repositories, and that is not a guarantee to rely on.
6. **Should the four dead CSS rules be deleted?** The removal policy says a plain delete is correct for internal code, and they are internal. Nothing depends on them. This is a two-minute change nobody has made.
7. **Should `Q4 2026` stand as the v4.0 target?** The previous document said Q3 2026, which is now in the past with nothing shipped. It was moved to Q4 in this audit as a placeholder rather than left visibly stale. Confirm or replace it.
8. **Should the guide's date-format instruction change to `M/D/YYYY` to match the template, or should the template's Instructions sheet change to `YYYY-MM` to match the guide?** See D7. Either is fine; both together are confusing.
9. **Are the metric targets (500 monthly visitors, 50 GitHub stars, 40 percent conversion) still the real goals?** They predate this audit, are almost entirely unmeasurable by design, and no one has reviewed them against reality. A target nobody checks is not a target.

---

## Working Practice

Concrete instructions for anyone, human or model, doing future work on this project.

### Before editing anything

1. Read this document's Tenets. Most rejected feature ideas are rejected by one of five sentences there, and finding out first saves the work.
2. Read the section of this document that covers the area you are touching. Data model, data flow, and conventions are all here.
3. Run `git status` and `git log --oneline -10`. The working tree is normally clean and every commit is on `main`, so anything unexpected there matters.
4. Read the actual file before changing it. This project has four source files totaling under 2,700 lines; there is no excuse for inferring behavior from a filename.
5. If the change touches user data (`localStorage`, the import format, the export format, the Excel headers), stop and read the Deprecation and Removal section first. There is no server backup, and a mistake there is permanent for every user who has one.

### Which document to open, by kind of change

| Kind of change | Open first | Then |
|---|---|---|
| Visual, layout, color, spacing, typography | `DESIGN.md` | `style.css`, or the `<style>` block in `index.html` for landing-page-only rules |
| New feature, or deciding whether to build one | `PRD.md` Tenets, then Non-Goals, then Roadmap | Feature List |
| Behavior of an existing feature | `PRD.md` Internal data flow | `app.js`, at the relevant banner section |
| Data model, storage, or import and export format | `PRD.md` Data models and Deprecation and Removal | `app.js` |
| Naming, formatting, comments, commit style | `PRD.md` Conventions | The nearest similar file |
| Prose in any document, UI copy, or a comment | `PRD.md` Writing Style | |
| Deleting anything | `PRD.md` Deprecation and Removal, public surface table | |
| Setup, deploy, rollback, an error | `PRD.md` Runbook | |
| Security question | `PRD.md` Security | |
| Something that looks wrong in the docs | `PRD.md` Documentation Versus Reality. It may already be a known, deliberate discrepancy. | |
| Anything at all, if you are new here | `README.md`, then this document top to bottom | |

### Never do these

| Never | Because |
|---|---|
| Rename or repurpose a `localStorage` key without a migration | It silently destroys every existing user's entire financial history. There is no server copy, no backup, and no error message. This is the worst thing that can be done to this project. |
| Add a build step, a bundler, or a framework | Tenet 3. It also invalidates the deploy boundary the removal policy depends on, since source and artifact are currently the same files. |
| Add analytics of any kind, including self-hosted | Tenet 1. If you believe there is an exception, change the tenet in writing first. |
| Silently correct a document to match the code | The document may hold the intent and the code may hold the bug. Record both and mark it a discrepancy, as every entry in Documentation Versus Reality does. |
| Find-and-replace `--` across the project | It will destroy every CSS custom property in `style.css` and every token reference in `DESIGN.md`. The em dash rule explicitly exempts them. |
| Drive Chrome for automated testing | It is the owner's day-to-day browser and driving it disturbs a live session. Use Edge; the path is in the Runbook. |
| Remove a compatibility entry, chain one, or reuse an address | A reused address silently serves the wrong content, which is worse than a 404 because nothing signals the error. |
| Change an Excel column header without accepting the old one too | Every user's existing spreadsheet is built against the current headers. The importer's `Investments` / `taxable` dual lookup is the pattern to copy. |
| Delete a changelog entry describing something that was later removed | Changelog entries record what happened, not what currently exists. History is not corrected. |
| Push a change you have not opened in a browser | There are no tests. Your click-through is the entire quality gate, and pushing to `main` deploys to production. |
| Wire up `authModal` without a security review | It is a password field with no destination, on a page holding financial data. |

### How to verify a change

There is no test suite, so verification is a manual checklist. Run the part that applies.

**Always:**

```bash
python -m http.server 8080
```

Open `http://localhost:8080/` and `http://localhost:8080/app.html`. DevTools console must be clean on both.

**If `app.js` or `app.html` changed**, walk the full workflow:

1. Add Snapshot for a month. Total card, all four category cards, both charts, and the history table update.
2. Add a second month. MoM appears on the total card and on all four badges, with the right sign.
3. Re-add the first month with different numbers. It updates in place rather than duplicating.
4. Template downloads and opens, with both sheets present.
5. Export downloads. Re-import the exported file: the numbers round-trip unchanged.
6. Print. The chart renders **on the first click**, which is the specific v3.8 regression to watch for.
7. Delete one snapshot, then Clear All. Both confirm first, and the empty states appear.
8. Reload. Data persists.
9. Collapse and expand both sections.

**If `style.css` or the `index.html` style block changed:**

1. Check at roughly 1400px, which is the design target.
2. Check the print preview, since `style.css` carries the entire print layer.
3. Check the landing page at 600px, which is the only screen breakpoint that exists.

**If a document changed**, run the writing style checks. Both, always, because one does not find the other:

```bash
grep -rn '—' README.md docs/ index.html app.html style.css app.js
grep -rn '&mdash;' README.md docs/ index.html app.html style.css app.js
```

Both should return only the deliberate exceptions recorded under Writing Style. Then confirm every internal link resolves: this project has broken its own README links once already (D1).

**If you drove a browser for any of this**, it was Edge. See Browser Testing.

### What to update afterwards

1. **`docs/PATCHNOTES.md`**, always. A new entry at the top with a version number, an ISO date, and the change filed under Added, Changed, Fixed, or Removed, each line in past tense. Every user-visible change gets an entry, including documentation-only changes, which is why v3.6, v3.7, and v3.9 exist.
2. **`docs/PRD.md`**, if the change touched behavior, the data model, the stack, the roadmap, a convention, or the technical debt list. Also update the Documentation Versus Reality table if the change resolves a row: mark it resolved, keep the row.
3. **`docs/DESIGN.md`**, if the change touched anything visual, added a component, or changed a token.
4. **`README.md`**, only if what the site does or who it is for changed. It should rarely need touching.
5. **`app.html`'s Patch Notes panel**, if it still exists when you read this. See Open Question 3.
6. **Risks and Open Questions**, if you answered one. Fold the answer into the relevant section and mark the question answered rather than deleting it.

Then commit in the house style (`type: lowercase imperative subject (vX.Y)`) and push to `main`. The push is the deploy.

---

## Documentation Audit Process

How the v3.9 audit was run, and how documentation should be handled from here.

### What the audit did

1. **Full codebase scan first, before touching any document.** Every file in the repository was read end to end: `app.js` (714 lines), `index.html` (767), `style.css` (696), `app.html` (469), `favicon.svg`, and `.claude/settings.local.json`. Git history, branches, working tree state, and the remote were inspected. The live URL was checked in both casings. The Edge binary path and the absence of Node were verified on the maintenance machine.
2. **Every document read in full**, then compared against the code line by line rather than skimmed for obvious errors.
3. **Merged rather than overwritten.** Where a document and the code agreed, the existing text was left alone. Where they contradicted each other, the original wording was kept and the observed reality added beside it, marked as a discrepancy. Seventeen discrepancies were found and are recorded in the table above, resolved and unresolved alike.
4. **Filled gaps.** Sections the codebase warranted but no document carried were written: Conventions, Writing Style, Browser Testing, Deprecation and Removal, Documentation Versus Reality, Risks and Open Questions, Working Practice, and this section.
5. **Adopted defaults only where the project had no rule.** Where the project already had a rule, the project's rule was documented and kept, and the difference from the default was flagged. The two-part version numbering is the clearest case: the standard calls for three-part semver, the project has used two-part across 24 releases, and the project's form was kept with the difference recorded in Conventions.
6. **Applied the writing style to every document written, then swept the rest of the project** and recorded the counts in the patch notes.

### The four-document structure

```
/project-root
├── README.md          Always root only, never inside /docs
└── /docs
    ├── PRD.md
    ├── DESIGN.md
    └── PATCHNOTES.md
```

| Document | Owns | Audience |
|---|---|---|
| `README.md` | What the site is, what it offers, who it is for, current status, where to go next | A general reader deciding whether to care. No commands, no versions, no install steps. |
| `docs/PRD.md` | Everything else: product, tenets, roadmap, metrics, architecture, data, security, runbook, conventions, risks | A developer or a model that needs to understand the whole project without reading source |
| `docs/DESIGN.md` | The visual system: color, type, spacing, breakpoints, components, accessibility, motion | Anyone changing how it looks |
| `docs/PATCHNOTES.md` | What changed, when, and why | Anyone asking when something changed |

**Do not add a fifth document.** The project has already run the other experiment: v3.6 created ten files in `/docs`, and v3.8 consolidated them back to three because ten were not being kept in sync. A new topic becomes a section in `PRD.md`, not a new file. Splitting is the failure mode this structure exists to prevent.

**`README.md` never moves into `/docs`.** It is the repository's front page on GitHub and must stay at the root.

### Ongoing rules

- **Every change updates `PATCHNOTES.md`.** Including documentation-only changes. The version number goes in the commit subject too.
- **Documentation is updated in the same commit as the code it describes**, not in a follow-up. A follow-up is a commit that does not get made.
- **Never silently correct a document to match the code.** Add the observed reality beside the original text and mark it a discrepancy. The document may hold the intent and the code may hold the bug; only the author knows which.
- **Keep resolved discrepancy rows.** The Documentation Versus Reality table is a record of what was found and decided, not a to-do list that empties out.
- **Answer open questions in place.** Fold the answer into the relevant section and mark the numbered question answered. Do not delete it.
- **Historical entries are never rewritten.** A patch note describing something later removed stays as written.

### When to run a full audit again

A full audit is warranted when any of these is true:

- A release changed behavior in more than one source file
- More than about six months have passed since the last one
- The Documentation Versus Reality table has accumulated open rows that nobody is resolving
- Someone reading the docs was misled by them, which is the strongest signal available and the reason D6 exists

The procedure is the one above: scan the whole codebase before opening a document, read every document in full, compare rather than assume, merge rather than overwrite, record rather than correct, and finish by writing down what was found.
