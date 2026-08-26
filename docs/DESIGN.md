# Net Worth Tracker - Design System

Authoritative source for the visual language of both pages. Where this document and the code disagree, the disagreement is recorded inline rather than silently resolved, because the document holds intent and the code holds current state, and either one can be the stale side.

---

## Design Philosophy

The app uses a dark, data-dense aesthetic modeled after developer tooling and financial dashboards, not consumer finance apps. The priority order is: legibility first, hierarchy second, color only when it adds meaning. Motion and decoration are minimized so the numbers stay the focus.

Two supporting rules follow from that. Color carries category identity (each of the four asset classes owns one hue and uses it everywhere it appears), and the single accent green is reserved for the brand and for actions, never for data. A reader should be able to tell a category apart from a call to action by hue alone.

---

## Color Palette

All tokens are defined as CSS custom properties on `:root` in `style.css`.

| Token | Hex | Usage |
|---|---|---|
| `--bg` | `#0d1117` | Page background |
| `--surface` | `#161b22` | Cards, header, nav, modals |
| `--surface2` | `#21262d` | Input backgrounds, hover states, table row hover |
| `--accent` | `#00d4a0` | Brand green: CTAs, active nav state, highlights, brand icon |
| `--text` | `#e6edf3` | Primary text |
| `--text-muted` | `#8b949e` | Labels, secondary text, placeholders |
| `--border` | `#30363d` | All borders and dividers |
| `--positive` | `#3fb950` | Positive MoM change badges |
| `--negative` | `#f85149` | Negative MoM change badges, danger button |
| `--cash` | `#4a9eff` | Cash Equivalents category (chart line and icon background) |
| `--taxable` | `#a371f7` | Taxable Investments category |
| `--retirement` | `#f78166` | Retirement Investments category |
| `--realestate` | `#ffa657` | Real Estate category |

### Literal colors used outside the token set

> **Discrepancy.** Earlier revisions of this document stated: "No hard-coded color values exist outside `:root` and `@media print`." That is not true of the current code. The statement is kept above as the recorded intent; the table below records what the code actually contains. Resolving it means either moving these literals onto tokens or amending the rule.

| Literal | Where | Why it exists |
|---|---|---|
| `#0d1117` | `style.css` (`.brand-icon`, `.btn-primary`, `.btn-save`, `.btn-hero-primary`, `.wf-num`), `index.html` inline styles | Text color on accent-filled surfaces. Duplicates `--bg` rather than referencing it. |
| `#4a9eff`, `#a371f7`, `#f78166`, `#ffa657` | `app.js` `COLORS` object | Chart.js cannot read CSS custom properties, so the category hues are restated in JavaScript. Kept in sync with `:root` by hand. |
| `#00d4a0`, `rgba(0,212,160,0.07)` | `app.js` `renderLineChart()` | Net Worth series line and area fill. Same constraint as above. |
| `#e6edf3`, `#8b949e`, `#21262d`, `#30363d`, `#161b22` | `app.js` chart options and `Chart.defaults.color` | Chart legend, tick, grid, and tooltip colors. Same constraint. |
| `#3fb950`, `#f85149` | `app.js` `renderTotalCard()`, `renderSnapshotHistory()` | Inline `style="color:..."` on generated MoM spans. |
| `#00a8e0` | `style.css` `.total-card::before` | Second stop of the accent gradient stripe. Has no token. |
| `#ffffff`, `#1f1f1f`, `#dadce0`, `#000000`, `#2f2f2f` | `style.css` `.google-btn`, `.apple-btn`, `.x-btn` | Vendor-mandated OAuth button colors. Correctly outside the palette. |
| `#000000`, `#ffffff`, `#f0f0f0` | `style.css` `@media print`, `app.js` `printReport()` | Deliberate monochrome print palette. See Print Design below. |
| `rgba(...)` tints of category and accent hues | `style.css` icon backgrounds, `index.html` badges and callouts | 6 to 15 percent alpha washes. No token; each is written out. |

The app is **dark-mode only**. There is no light/dark toggle and no `prefers-color-scheme` handling. The print stylesheet is the only light surface in the project.

### Alpha tint convention

Category and accent backgrounds are the corresponding hue at low alpha rather than a separately chosen dark tint. The observed steps are `0.06` (subtle callout), `0.08` to `0.12` (badge and icon backgrounds), `0.15` (category icon tiles and MoM badges), and `0.2` to `0.3` (borders on tinted surfaces). Follow those steps rather than inventing new ones.

---

## Typography

**Font stack**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`. System fonts only. No web fonts are loaded, which is deliberate: it removes a network dependency and renders in the user's native UI font on every platform.

**Base size**: 14px, set on `body`.

| Role | Size | Weight | Line height | Usage |
|---|---|---|---|---|
| Hero heading (H1) | `clamp(28px, 5vw, 48px)` | 800 | 1.15 | Landing page hero only |
| Section title (H2) | `clamp(20px, 3vw, 28px)` | 700 | inherit | Landing page section headings |
| CTA heading | 26px | 700 | inherit | `.lp-cta h2` |
| Modal title | 18px | 700 | inherit | `.modal-header h2` |
| Card heading (H3) | 15px | 600 | inherit | `.chart-card h3`, `.section-header h3`, `.tutorial-header h3` |
| Sub-heading (H4) | 13-14px | 600 | inherit | `.patch-version h4`, `.need-text h4`, `.workflow-card h4` |
| Body | 14px | 400 | 1.5 | General content, form inputs |
| Guide body | 13px | 400 | 1.55-1.7 | Landing page paragraphs and step descriptions |
| Table cell | 13px | 400 | inherit | `.snapshot-table td` |
| Table header | 11px | 500 | inherit | `.snapshot-table th`, uppercase, `0.05em` tracking |
| Caption / label | 12-13px | 400-500 | 1.5 | Form labels, category names, footer |
| Eyebrow | 11px | 700 | inherit | `.section-eyebrow`, uppercase, `0.1em` tracking |
| Badge | 10-11px | 600-700 | inherit | `.mom-badge`, `.free-badge` |
| Total net worth figure | **48px** | 700 | 1.0 | `.total-amount`, primary KPI on the app page |
| Category value | 26px | 700 | inherit | `.category-value` |
| Code / UI label | 11-12px | 500 | inherit | `.ui-label` chips, `.patch-version code` |
| Print output | 9-24px | 700-900 | 1.3-1.6 | All print styles use bold for laser printer legibility |

> **Discrepancy.** Earlier revisions listed the total net worth figure as 28-36px. `style.css` sets `.total-amount { font-size: 48px }`. The code value is recorded above. If 28-36px was the intended design, the CSS is the thing to change; if 48px is intended, this note can be deleted.

Uppercase with letter-spacing is used only for eyebrows, table headers, and print labels. Body copy is never uppercased.

---

## Spacing System

Base unit: **4px**. Effectively every spacing value in the project is a multiple of 4, with three exceptions noted below.

| Value | Usage |
|---|---|
| 1-2px | Badge vertical padding, hairline offsets |
| 4px | Tight gaps, small radii, nav link gap |
| 6-8px | Button vertical padding, gap between nav items, icon gap |
| 10-12px | Card inner padding (compact), form group gap, modal button padding |
| 14px | Grid gaps (`need-grid`, `workflow-grid`), modal body gap, `btn-save` padding |
| 16px | Standard grid gap on the app page, category header margin |
| 20px | Container section gap, card padding, section card padding |
| 22-24px | Nav horizontal padding, container padding, modal padding, hero horizontal padding |
| 28px | Hero button horizontal padding, total card vertical padding |
| 32px | Total card horizontal padding, hero paragraph margin |
| 36-72px | Landing page section vertical padding |

Exceptions to the 4px grid: `7px 14px` on `.btn-outline`, `11px` on `.oauth-btn` and `.btn-dismiss`, and `13px 28px` on the hero buttons. These are optical adjustments, not a second scale, and should not be treated as precedent.

**Border radius scale**: 3-4px (inline chips, small buttons), 5px (print boxes), 6px (nav buttons, brand icon), 8px (inputs, primary buttons, callouts), 10px (need-card icon tiles), 12px (all cards and modals), 50% or 99px (circular numerals and pill badges).

**Max content width**: 1400px on the app page (`.container`), 900px on landing page sections (`.lp-section`), 720px on the hero, 540px on hero body copy, 620px on section subtitles, 480px on modals (420px inactivity, 400px auth).

---

## Breakpoints

There is exactly one media query for screen layout in the entire project, plus one for print.

| Breakpoint | File | Trigger | Changes |
|---|---|---|---|
| `max-width: 600px` | `index.html` `<style>` | Mobile portrait, landing page only | `.sheet-mock` drops to 3 columns and hides cells 4 and 5; `.lp-nav` padding drops from 24px to 16px; `.lp-section` padding drops from 24px to 16px; `.lp-nav-links a.lp-link` hidden |
| `print` | `style.css` | Any print or print preview | Forces letter portrait at 0.4in margins, white background, black text; hides everything marked `.no-print`; reveals `.print-report` |

**The app page has no breakpoints.** `app.html` inherits only `style.css`, which contains no screen media query. The consequences on a narrow viewport are concrete and worth stating plainly: `.category-grid` stays locked at `repeat(4, 1fr)` so the four cards compress rather than stack; `.charts-row` stays at `3fr / 2fr`; `.header-actions` wraps (it has `flex-wrap: wrap`) but the seven buttons consume most of a phone screen; and `.snapshot-table` has 8 columns with no horizontal scroll container, so it overflows. Fluid behavior comes only from `max-width: 95vw` on modals and `width: 100%` on chart canvases.

Making the app page responsive is tracked as planned work for v4.0. Until then, any new app-page component should be built so that adding breakpoints later does not require restructuring the markup: prefer grid and flex containers over fixed widths.

---

## Component Patterns

### Buttons

Every interactive control on both pages is one of these. Do not introduce a new button style without adding it here first.

| Class | Style | Usage |
|---|---|---|
| `.btn-outline` | `--surface2` fill, `--border` border, `--text` color, 7px/14px padding, 6px radius, 13px | All nav and action buttons on both pages. The default. |
| `.btn-nav-active` | Accent border and accent text, extends `.btn-outline` | Current-page nav indicator. Applied by hand in each page's markup; no JavaScript involved. |
| `.btn-support` | `inline-flex`, extends `.btn-outline` | External support link. The extra class exists only so an `<a>` aligns like a `<button>`. |
| `.btn-save` | Full-width accent fill, `#0d1117` text, 14px padding, 15px/600 | Primary action inside every modal. |
| `.btn-danger-sm` | Transparent fill, `--negative` border and text, inverts to solid red on hover | Clear All in the Snapshot History header. The only destructive control in the UI. |
| `.btn-dismiss` | `--surface2` fill, muted text, full width | Secondary action in the inactivity modal. |
| `.btn-hero-primary` | Accent fill, 13px/28px padding, 15px/700 | Hero and CTA primary buttons on the landing page. |
| `.btn-hero-secondary` | `--surface2` fill, same metrics as above | Hero secondary button. |
| `.oauth-btn` | Full width, vendor colors, 18px inline SVG icon, lifts 1px on hover | Google, Apple, and X buttons in the auth modal. The only components allowed to break the palette. |
| `.collapse-btn` | `--surface2`, muted text, `pointer-events: none` | Expand/Collapse label. Display only: the click target is the whole `.section-header`, and disabling pointer events on the label is what prevents a double-fire. |
| `.delete-btn` | Bare icon button, muted, turns `--negative` on hover | Per-row delete in the snapshot table. |
| `.btn-primary` | Accent fill, 8px/16px padding, 13px/600 | **Defined in `style.css` but used nowhere.** Dead rule, left in place. See notes at the end of this document. |

Rules: an anchor styled as a button carries `style="text-decoration:none"` inline, since no global reset removes it. Buttons never animate their size or position except the 1px lift on `.oauth-btn`. Destructive actions always pass through a native `confirm()` before acting.

### Cards

| Class | Description |
|---|---|
| `.total-card` | Full-width hero card, 28px/32px padding, 3px top stripe using `linear-gradient(90deg, var(--accent), #00a8e0)` drawn with `::before` under `overflow: hidden` |
| `.category-card` | Grid item in the fixed 4-column `.category-grid`; border transitions to accent on hover |
| `.chart-card` | Chart container; `.chart-large` and `.chart-small` are layout hooks with no styles of their own, sized by the `3fr / 2fr` grid on `.charts-row` |
| `.section-card` | Collapsible wrapper for Snapshot History and Patch Notes; `overflow: hidden` clips children to the 12px radius |
| `.need-card` | Landing page requirement card: tinted icon tile plus title plus description |
| `.workflow-card` | Landing page numbered step, accent circle numeral |
| `.tutorial-block` | Landing page step-group: header row plus a `.steps` list separated by hairline rules |

Card conventions: `--surface` fill, 1px `--border`, 12px radius, 20px padding unless stated otherwise. Cards do not use box shadows anywhere in the project; separation comes from the border and from the background step between `--bg` and `--surface`.

### Forms

| Class | Behavior |
|---|---|
| `.form-group` | Column flex, 6px gap, label above input |
| `.form-row` | Row flex, 12px gap, used to pair two `.form-group`s side by side |
| `.form-input` | `--surface2` fill, `--border` border, 8px radius, 10px/12px padding, 14px, `font-family: inherit`, full width; focus removes the outline and turns the border accent |
| `.date-input` | Extends `.form-input` with accent text and an inverted native calendar picker icon |

Focus styling on inputs replaces the browser outline with an accent border. This is the one place in the project where a default focus indicator is overridden, and it is a known accessibility risk noted below. Every input in the markup has a sibling `<label>`, though the pairing is positional rather than by `for`/`id`.

### Modals

All modals share `.modal-overlay` (fixed inset 0, `rgba(0,0,0,0.65)` scrim, `backdrop-filter: blur(3px)`, `z-index: 1000`) wrapping `.modal` (480px, `max-width: 95vw`, `max-height: 90vh`, scrolls internally). Visibility is toggled by setting `style.display` to `flex` or `none` directly from JavaScript. There is no open or close animation, no focus trap, and no Escape-key handler.

| ID | Purpose | Dismissal |
|---|---|---|
| `addSnapshotModal` | Manual snapshot entry: month input plus four numeric fields | Close button, overlay click |
| `pasteDataModal` | Excel file upload for import | Close button, overlay click |
| `inactivityModal` | Backup reminder, shown at most twice | Buttons only. Deliberately has no close button and no overlay-click handler, so the user has to make a choice. |
| `authModal` | Create Account placeholder | Close button, overlay click |

### Badges, chips, and callouts

| Class | Rule |
|---|---|
| `.mom-badge` | 11px/600, 2px/7px padding, 4px radius. Three states: `.positive`, `.negative`, `.neutral`. Class and text content are set together in `renderCategoryCards()`. |
| `.ui-label` | Inline chip naming a real UI element in the guide, so instructions look like the thing they point at. Variants `.accent` and `.green`. |
| `.free-badge` | 10px/700 green pill on the landing page requirement cards |
| `.hero-badge` | Accent pill above the hero heading, uppercase, `0.08em` tracking |
| `.tip` | Accent-tinted callout with a leading emoji, used for asides in the guide |
| `.section-eyebrow` | Accent uppercase kicker above a section title |

### Empty states

Two patterns, and they are not interchangeable. `.empty-state` is centered muted text written into the container in place of content, used by the history table. `.chart-empty` is a permanently present overlay, absolutely centered in `.chart-container` with `pointer-events: none`; the renderer toggles it and the canvas in opposite directions. Use the overlay form whenever the element being replaced is a canvas, because a canvas cannot hold fallback text.

### Icons

There is no icon library. Icons are emoji written as HTML entities in the markup (`&#x1F3E6;` and so on), sized by `font-size` and centered in a tinted rounded tile. The three OAuth marks are the only inline SVGs, and each carries `aria-hidden="true"`. The favicon is an SVG wrapping a single emoji glyph, which is why it renders as the platform's own artwork rather than a fixed image.

### Elevation and layering

| Layer | z-index | Notes |
|---|---|---|
| Page content | auto | |
| Sticky headers (`.header`, `.lp-nav`) | 100 | Both stick to `top: 0` |
| Modal overlays | 1000 | All four share the same value; only one is ever open at a time |
| Off-screen print canvas | none | Positioned at `left: -9999px` with `visibility: hidden`, removed from the DOM after capture |

---

## Print Design

The print report is a separate design system with its own rules, and those rules exist because of a specific target: an ordinary monochrome office laser printer.

- **Pure black and white only.** `#000000` text, borders, and chart lines on `#ffffff`. Greys were removed in v2.5 because printer dithering renders them unpredictably across models. `#f0f0f0` is the single exception, used as the chart's area fill.
- **Bold everywhere.** Weights run 700 to 900 across all print text. A regular weight loses definition at typical laser resolutions.
- **Heavy borders.** 2px on boxes and table headers, 3px under the report header and on the chart line. 1px is reserved for table cell rules.
- **Layout**: letter portrait, 0.4in margins, set through `@page`. A 5-column KPI grid, then a full-width chart box, then the last-12-months table.
- **Zebra striping is disabled deliberately.** Both `tr:nth-child(even) td` and `tr:nth-child(odd) td` are set to `#ffffff` so no row band survives to the printed page.
- The chart is rasterized to a PNG data URI before printing rather than printed as a live canvas, because print rendering of canvases is inconsistent across browsers.

Anything added to the app page must carry `.no-print` unless it is meant to appear on paper.

---

## Accessibility Standards

**Target**: WCAG 2.1 AA, best effort. The project has never been formally audited, and that qualifier should stay until one is run.

| Requirement | Status |
|---|---|
| Color contrast, primary text | `#e6edf3` on `#0d1117`, roughly 13:1, passes AA and AAA |
| Color contrast, muted text | `#8b949e` on `#0d1117`, roughly 6:1, passes AA for normal text |
| Color contrast, accent text | `#00d4a0` on `#0d1117`, roughly 8:1, passes AA |
| Color contrast, accent fills | `#0d1117` text on `#00d4a0`, roughly 8:1, passes AA |
| Keyboard navigation | Controls are native `<button>` and `<a>` elements, so tab order follows DOM order |
| Focus styles | Browser defaults are kept everywhere except `.form-input:focus`, which sets `outline: none` and signals focus with border color alone |
| Semantic HTML | `<header>`, `<nav>`, `<main>`, `<footer>`, and a single `<h1>` per page |
| ARIA | `aria-hidden="true"` on the decorative OAuth SVGs. No other ARIA in the project. |
| Form labels | Every input has a visible `<label>`, positionally associated rather than linked by `for`/`id` |
| Reduced motion | No `prefers-reduced-motion` handling. Low risk given how little motion exists, but Chart.js runs its default entrance animation regardless. |

**Known gaps**, all open:

- No skip-navigation link on either page.
- Chart `<canvas>` elements have no `aria-label`, `role="img"`, or text alternative, so both charts are invisible to a screen reader. The snapshot table carries the same data, which is a partial mitigation, but nothing tells the user that.
- MoM direction is conveyed by color plus an arrow glyph on the category badges, but the total card's MoM line and the history table's MoM cells use color alone in an inline `style`, which fails on its own for a color-blind reader.
- `.section-header` is a clickable `<div>` with `onclick`, not a button. It is not focusable and cannot be operated from the keyboard, so neither collapsible section can be toggled without a mouse.
- Modals do not trap focus, do not move focus on open, do not restore it on close, and do not close on Escape.
- `.form-input:focus` removes the outline in favor of a border color change, which is a weaker indicator than the default ring.
- Native `alert()` and `confirm()` are used for all messaging. They are accessible, but they give no styled context and are easy to miss on some mobile browsers.

---

## Animation and Motion

Motion is minimal and functional. No decorative animation exists in the project.

| Element | Transition | Purpose |
|---|---|---|
| Button hover | `background 0.15s` (and `color 0.15s` where the fill inverts) | Confirm interactivity |
| Category card hover | `border-color 0.15s` | Confirm the card is a live region |
| Accent-filled button hover | `opacity 0.15s` to 0.85-0.88 | Confirm interactivity without a color change |
| OAuth button hover | `opacity 0.15s`, `transform 0.1s` translateY(-1px) | The only positional motion in the UI |
| Landing page nav link hover | `color 0.15s`, `background 0.15s` | Rule is present; markup using it is not |
| Modal open and close | None. `display` is toggled directly. | Instant |
| Section collapse and expand | None. `display` is toggled directly. | Instant |
| Chart render | Chart.js default entrance animation | Left on for on-screen charts; forced to `duration: 0` for the print capture |

**Timing**: 0.15s for state changes, 0.1s for the one transform. There is no easing declaration anywhere, so everything uses the CSS default `ease`. Nothing in the project animates for longer than 150ms.

**Rules**:

- Do not animate data or status elements. Numbers, badges, and table rows update instantly.
- Do not add entrance animations to modals. They open in response to a deliberate click, and a delay reads as lag.
- If a fifth timing value is ever needed, add it here first. Three values across a whole project is the point.

---

## Notes for a Model Working on This Project

Things that are not obvious from reading a single file:

1. **`style.css` is shared by both pages; `index.html` adds its own `<style>` block on top.** Landing-page-only rules live inline in `index.html` between lines 9 and 340. Editing `style.css` to change the landing page will usually be the wrong file.
2. **Category color is defined twice**, once in `:root` and once in the `COLORS` object in `app.js`, because Chart.js reads JavaScript values rather than CSS variables. Changing a category hue means editing both. There is no mechanism enforcing the match.
3. **Some markup is generated as HTML strings in `app.js`** (`renderSnapshotHistory()`, `printReport()`) and carries inline `style` attributes. Those styles cannot be overridden from `style.css` without `!important`, so restyling the history table or the print report means editing the template literals in `app.js`.
4. **The collapse control is the section header, not the button.** `.collapse-btn` has `pointer-events: none` and is a label. Any new control placed inside a `.section-header` needs `event.stopPropagation()` in its handler, which is exactly what `clearAllData(e)` does.
5. **Dead CSS is present and is being left alone deliberately.** `.btn-primary`, `.lp-nav-links` with `a.lp-link`, and `textarea.form-input` have no matching markup: the landing page nav links were replaced by `.btn-outline` buttons in v3.3, and the import textarea was replaced by a file input in v2.1. They are listed here so the next contributor does not assume they are in use. Removing them is safe (they are internal, not part of any public contract) but has not been done.
6. **There is no CSS reset beyond one line.** `*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }` is the whole reset. Lists, links, and headings keep their default typography unless a rule overrides them, which is why `text-decoration: none` appears inline on button-styled anchors.
7. **The design targets a desktop viewport.** Judge any new app-page layout at roughly 1400px first. It will not be checked at 375px by the current CSS, and pretending otherwise produces layouts that look responsive but are not.
