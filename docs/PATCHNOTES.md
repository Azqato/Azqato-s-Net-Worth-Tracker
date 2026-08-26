# Net Worth Tracker - Patch Notes

All changes listed newest first.

Versions use the project's established two-part scheme, `vMAJOR.MINOR`. See PRD.md, Conventions, Versioning, for why this differs from three-part semantic versioning and why it was kept.

Historical entries are never rewritten. An entry describing something that was later removed stays exactly as written, because it records what happened at the time rather than the current state.

---

## v3.9 - 2026-08-25 - Full Documentation Audit

### Added
- Added a Conventions section to PRD.md covering naming, formatting, file organization, comment density, error handling, commit message style, branching, and versioning, all derived by reading the code and the git history rather than from any style guide
- Added a Writing Style section to PRD.md adopting the em dash prohibition as the project's prose rule, with the CSS custom property and command-line flag exemptions stated explicitly and the standalone no-data glyph recorded as a deliberate exception
- Added a Browser Testing section to PRD.md establishing Microsoft Edge as the browser driven for automated testing, with the reasoning recorded and the resolved binary path for Windows, macOS, and Linux
- Added a Deprecation and Removal section to PRD.md defining the public-facing versus internal split, stating where this project draws the deploy boundary, listing the public surface item by item, and recording that the project has no redirect mechanism beyond a meta refresh stub
- Added a Retired Items table listing every removed file, feature, and URL with its version, date, and replacement
- Added a Documentation Versus Reality section to PRD.md recording all 17 discrepancies found during the audit, resolved and unresolved alike, each with the source trusted and the reason
- Added a Risks and Open Questions section to PRD.md covering what was not verified, fragile areas, changes that are dangerous without more context, work in progress, and nine numbered open questions for the author
- Added a Working Practice section to PRD.md with a table mapping each kind of change to the document to open first, a never-do list with reasons attached, a manual verification checklist, and what to update after a change
- Added a Documentation Audit Process section to PRD.md describing how this audit was run and how documentation should be handled going forward
- Added a full press release structure to PRD.md: headline, subheadline, dateline, opening, problem statement, solution description, customer quote, call to action, and company boilerplate
- Expanded the external FAQ in PRD.md from 10 to 24 questions, adding coverage of pricing, availability, technical requirements, competitive differentiation, known limitations, and support
- Added ROI rationale and roadmap direction questions to the internal stakeholder FAQ
- Added reporting cadence to every metrics table and a consolidated cadence summary
- Added target dates to the roadmap milestone table and a per-milestone feature breakdown for v4.0, v4.1, and v5.0
- Added an environment variable reference to the Runbook stating definitively that the project defines and requires none
- Added a prerequisites table to the Runbook recording that Node.js is absent from the maintenance machine and that Python 3.14.3 is the local server of record
- Added a public function surface table to PRD.md documenting all 17 global functions with their inputs, effects, and failure behavior, in place of an API section
- Added documentation of the import parser's silent behavior: unparseable dates are dropped without a message, and non-numeric amounts are coerced to zero
- Added documentation that month-over-month is computed from array adjacency rather than calendar adjacency, so a gap in months is still labeled MoM
- Added a Print Design section to DESIGN.md recording the monochrome rules and the reasoning behind each
- Added a table of every literal color used outside the token set to DESIGN.md, with the reason each exists
- Added line heights, an elevation and layering table, a border radius scale, an alpha tint convention, a forms subsection, an icons subsection, and a badges and chips subsection to DESIGN.md
- Added a Notes for a Model Working on This Project section to DESIGN.md covering the seven non-obvious facts about the codebase that a single file does not reveal
- Added an inventory of dead CSS (`.btn-primary`, `.lp-nav-links`, `a.lp-link`, `textarea.form-input`) to DESIGN.md and to Known Technical Debt

### Changed
- Rewrote README.md for a general reader. Removed all install commands, ports, build instructions, deploy steps, dependency versions, and the tech stack table; every one of them is preserved in the PRD Runbook and Technical Requirements sections. Added a plain-language description of what each page offers, who the site is for, and the current status.
- Replaced the README's documentation table, which linked to seven files deleted in v3.8, with the three files that actually exist
- Rewrote DESIGN.md to record observed reality alongside documented intent wherever the two diverged, rather than silently correcting either
- Expanded the breakpoints section of DESIGN.md to state the concrete consequences of the app page having no breakpoints, rather than noting the absence in passing
- Expanded the accessibility gap list in DESIGN.md from three items to seven, adding the non-keyboard-operable section headers, the missing modal focus management, the suppressed input focus ring, and the color-only MoM indicators on the total card and history table
- Expanded the Known Technical Debt table in PRD.md from 6 rows to 12
- Expanded the data model documentation to record the invariants the code maintains, the fact that `date` rather than `id` is the real primary key, and that `total` is stored rather than derived
- Moved the v4.0 milestone target from Q3 2026, which had passed with nothing shipped, to Q4 2026 as a placeholder pending confirmation
- Applied the new writing style to every document in the audit

### Fixed
- Swept em dashes from the entire project. 45 replacements were made in source files: 8 in `app.js` (three code comments, two inactivity modal strings, the template title, and one instruction line), 1 in `style.css` (a section banner), 9 in `index.html` (the page title and eight lines of guide copy), and 27 in `app.html` (24 patch note version headings using `&mdash;` and three lines of prose). Three instances remain in `app.js` by design: the standalone no-data glyph in the MoM badge, the history table, and the print report, which is a display symbol rather than punctuation and is recorded as an exception in the PRD Writing Style section.
- Swept em dashes from all four documentation files as part of rewriting them: 6 in README.md, 50 in PRD.md, 12 in DESIGN.md, and 37 in PATCHNOTES.md. The `&mdash;` entity form appeared only in `app.html`. No double-hyphen punctuation was found anywhere; every `--` in the project is either a CSS custom property or a command-line flag, both of which are exempt.
- Corrected the README's local development guidance, which offered `npx serve .` on a machine with no Node.js runtime installed

### Removed
- Removed the developer-facing sections from README.md: Tech Stack, Prerequisites, Installation, Running Locally, Environment Variables, Build, and Deploy. All content was preserved in PRD.md rather than discarded.

### Notes
- No source file behavior changed in this release. The source edits were punctuation only.
- Six discrepancies (D3 through D7 and D15) require edits to `index.html` or `app.html` and were left unresolved, because this audit's write scope was the documentation files. D6 is the significant one: the guide's spreadsheet mock shows a column headed `Taxable`, which the importer does not read, so a user following the guide literally imports their taxable investments as zero with no warning. Tracked as Open Question 1.

---

## v3.8 - 2026-06-10 - Print Chart First-Click Fix

### Fixed
- Print button now correctly renders the Net Worth chart on the first click
- Root cause: Chart.js 4.4.0 uses `requestAnimationFrame` internally even with `animation.duration: 0`, so calling `canvas.toDataURL()` synchronously after `new Chart()` captured a blank canvas on the first call
- Fix: deferred `toDataURL()` and `window.print()` to the next animation frame tick via `requestAnimationFrame`, guaranteeing the canvas is fully painted before capture

### Changed
- Consolidated `/docs/` from 10 files to 3: PRD.md, DESIGN.md, and PATCHNOTES.md

### Removed
- Removed `docs/TRD.md`, `docs/PRFAQ.md`, `docs/TENETS.md`, `docs/METRICS.md`, `docs/ROADMAP.md`, `docs/SECURITY.md`, and `docs/RUNBOOK.md`, all folded into PRD.md under their respective sections

---

## v3.7 - 2026-06-09 - URL Lowercase Migration

### Changed
- Updated live site URL from `https://azqato.github.io/Net-Worth-Tracker/` to `https://azqato.github.io/net-worth-tracker/` across all documentation
- Updated GitHub repository URL references from `Azqato/Net-Worth-Tracker` to `Azqato/net-worth-tracker` in README.md, RUNBOOK.md, and TRD.md
- Updated `git clone` and `cd` command examples in README.md and RUNBOOK.md to reflect the lowercase repository name

---

## v3.6 - 2026-06-08 - Documentation Audit and Restructure

### Added
- Created `/docs/` directory to house all project documentation
- Added `/docs/PRFAQ.md`, a press release and internal and external FAQ
- Added `/docs/TENETS.md`, product principles and decision framework
- Added `/docs/METRICS.md`, north star metric, targets, and measurement methods
- Added `/docs/ROADMAP.md`, current phase, milestones, and deferred items
- Added `/docs/SECURITY.md`, authentication model, data storage, attack surface
- Added `/docs/RUNBOOK.md`, local setup, build, deploy, rollback, and common errors

### Changed
- Moved `PRD.md` to `/docs/PRD.md` and restructured it to include problem statement, personas, goals, non-goals, user stories, feature list, constraints, assumptions, and success criteria
- Moved `TRD.md` to `/docs/TRD.md`, updated the folder structure section to reflect `/docs/`, and added a known technical debt section
- Moved `Design.md` to `/docs/DESIGN.md` and added design philosophy, spacing system, breakpoints, accessibility standards, and animation and motion sections
- Moved `PatchNotes.md` to `/docs/PATCHNOTES.md` and converted it to semantic versioning with dated entries
- Updated `README.md` with developer-oriented sections: prerequisites, installation, local dev, environment variables, build and deploy instructions, and a link to `/docs/`

### Removed
- Root-level `PRD.md`, `TRD.md`, `Design.md`, and `PatchNotes.md`, superseded by their `/docs/` equivalents

---

## v3.5 - 2024-06-01 - Codebase Cleanup and Documentation

### Added
- `PatchNotes.md`, `Design.md`, `PRD.md`, and `TRD.md` added to the project root

### Changed
- Updated `README.md` with accurate button labels and the current feature list

### Fixed
- "As of No data yet" display text corrected to "No data yet" on the app page

### Removed
- Stale server files (`index.js`, `package.json`, `data.json`) left over from an early Node.js prototype
- Verbose multi-line comment blocks in `style.css` and `app.js`

---

## v3.4 - Nav Button Polish

### Changed
- Support button moved to sit between Add Snapshot and Guide in the app nav

### Removed
- Emojis removed from all navigation buttons for a cleaner look

---

## v3.3 - Unified Button Style

### Changed
- All navigation buttons across both pages converted to the same uniform outline style (`.btn-outline`)
- Landing page section links (Setup, Import, Export) converted from text links to matching outline buttons
- Add Snapshot button changed from green fill to outline style

---

## v3.2 - Navigation Cleanup

### Added
- Guide and App buttons added to the far right of navigation on all pages
- Active page highlighted with an accent-color border (`.btn-nav-active`)

---

## v3.1 - Landing Page and Guide

### Added
- Dedicated landing page at the site root (`index.html`) with step-by-step Setup, Import, and Export tutorials
- Guide button in the app navigation bar linking back to the landing page

### Changed
- Tracker app moved from `index.html` to `app.html`; the landing page is now the public entry point

---

## v3.0 - Support Button Repositioned

### Changed
- Support button moved to the left of the Guide button in the navigation bar

---

## v2.9 - Footer and Support Link

### Added
- "Built by Azqato" footer on all pages linking to `azqato.github.io`
- Support button in the navigation bar linking to the support page

---

## v2.8 - Money Bag Favicon

### Added
- Money bag emoji favicon implemented as an SVG (`favicon.svg`) for crisp rendering in all browsers and bookmarks

---

## v2.7 - Enhanced Monochrome Printer Visibility

### Changed
- All print text uses bold font weight (700 to 900) for maximum visibility on monochrome laser printers
- Border widths increased from 1px to 2px and 3px for crisp definition
- Font sizes increased 10 to 20 percent for improved legibility
- Line height and chart line width increased (3px) for crisp rendering without dithering

---

## v2.6 - Export Format Standardization

### Changed
- Export column format now matches the template and import format exactly (Date, Net Worth, Cash, Investments, Retirement, Real Estate)
- Column widths standardized across export, template, and import
- Exported files can be re-imported directly without reformatting

---

## v2.5 - Monochrome Laser Printer Optimization

### Changed
- Print report uses pure black (`#000000`) exclusively for all text, borders, and lines
- Eliminated all grayscale variants that cause dithering inconsistencies across printer models

---

## v2.4 - Print Report Improvements

### Changed
- Snapshot history on the print report expanded from the last 5 to the last 12 months
- Net Worth Over Time chart on print shows the total net worth line only; category lines removed
- Net Worth Over Time chart takes a full-width row on the print layout

### Removed
- Allocation chart removed from the print layout

---

## v2.3 - Clear All Data

### Added
- Clear All button in the Snapshot History header that deletes all snapshots at once
- Confirmation prompt required before data is removed

---

## v2.2 - Simplified Column Format

### Changed
- Template and import now use condensed column headers: Date, Net Worth, Cash, Investments, Retirement, Real Estate
- Date column format standardized to M/D/YYYY

---

## v2.1 - Excel Import

### Changed
- Import Data now accepts an Excel (`.xlsx`) file instead of raw JSON
- Rows with missing or malformed dates are automatically skipped

---

## v2.0 - Allocation Chart Labels

### Changed
- Allocation chart legend now shows an inline percentage per category (for example, "Cash (5%)") with no hover required

---

## v1.4 - Print and PDF Report

### Added
- Print function produces a clean 8.5 by 11 letter-portrait PDF report
- Report includes a KPI grid, the Net Worth Over Time chart, and a last-12-snapshot history table
- `@media print` CSS layer forces monochrome output and hides all UI chrome
- Chart images captured via the Canvas API for accurate print fidelity

---

## v1.3 - Collapsible History and Print Preview

### Added
- Snapshot History section collapse and expand toggle
- Patch Notes section collapse and expand toggle

---

## v1.2 - Excel Template and MoM Indicators

### Added
- Excel (`.xlsx`) template download with pre-formatted columns and an Instructions tab
- Month-over-month percentage change badges on all four category cards and the Total Net Worth card

---

## v1.1 - Chart Enhancements and Allocation Fix

### Added
- Hover tooltips on all charts show dollar value and percentage of portfolio

### Fixed
- Allocation percentage calculations now correctly computed from the latest snapshot total

### Changed
- Line chart shows all five series (Net Worth plus the four categories)

---

## v1.0 - Initial Release

### Added
- Net worth tracking across four categories: Cash Equivalents, Taxable Investments, Retirement Investments, Real Estate
- Add Snapshot modal for monthly data entry
- Net Worth Over Time line chart and Allocation doughnut chart
- Snapshot history table with per-row delete support
- Export to JSON and Paste/Import data
- Data stored in browser `localStorage`, which persists across visits until the cache is cleared
