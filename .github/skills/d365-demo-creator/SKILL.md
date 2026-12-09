---
name: d365-demo-creator
description: Interactive wizard that builds realistic, clickable, single-file HTML demos of Dynamics 365 (Customer Service, Sales, Field Service, Project Operations) that look and behave like a real environment – full navigation, views, forms, business process flows, Copilot, Teams and a guided story. Use when someone asks for a D365 demo, click-through or mock-up.
---

# D365 Demo Creator Skill

> **Purpose**: Interactive wizard that captures the scenario, then builds a **single-file, offline HTML demo that is indistinguishable from a real Dynamics 365 model-driven app** – every menu, view, tab, field, button and side pane is present and clickable, with a guided story running through it.

The bar for every demo: **someone watching should believe they are looking at a live D365 environment.** The audience can click anywhere – navigation, records, tabs, Copilot, Teams – and it responds plausibly, while the presenter can still follow a scripted flow.

Reference implementation: `templates/service-scenarios/customer-service-hub-reference.html` (Flora Food Group – Customer Service Hub). Reuse its structure, CSS and component patterns; do not restart from a blank page.

"What good looks like" examples: `existing-demos/hisense/` – `Hisense_D365_Repair_Journey_Demo.html` (full click-through across Contact Centre, Customer Service and Field Service, with its `.spec.json`) and `Hisense_5min_Client_Demo.html` (short client-facing version). Match their level of realism, story flow and polish.

**Running outside the repo:** if these paths don't exist locally, fetch them from GitHub instead – do not skip them. Base URL `https://raw.githubusercontent.com/gould6/d365-demo-builder/main/` + the path (URL-encode spaces, e.g. `reference/screenshots/field%20service/`). List folder contents via `https://api.github.com/repos/gould6/d365-demo-builder/contents/<path>`. Save the finished demo in the user's chosen folder, not the repo.---

## 🎯 START HERE

1. Run the **10-question wizard** (Part A). Ask questions in 2 batches using forms where available (Q1–5 business context, Q6–10 demo shape).
2. Research client branding and read the **reference screenshots** for the chosen module in `reference/screenshots/<module>/`.
3. Produce the **demo specification** (Part B) – save as JSON next to the demo.
4. Build the HTML to the **Realism Build Standard** (Part C). This is mandatory, not optional polish.
5. Run the **QA checklist** (Part D) before handing over.

---

## PART A – THE WIZARD (10 questions)

1. **Business goal** – 1–2 sentences on the outcome to showcase.
2. **Champion scenarios** – 2–5 workflows/themes.
3. **Pain points** – top 3 (these become the closing slide).
4. **Primary D365 module** – Customer Service Hub · Sales Hub · Field Service · Project Operations · Cross-module (name primary + supporting). Note: Contact Center / Copilot Service workspace is a *different app shell* – only use it if explicitly asked.
5. **Client name & industry** – research official brand colours, logo wordmark and tone. Use the client's primary colour for the app header (D365 theming) and a small text wordmark – never hot-link external images.
6. **Personas** – name, title, responsibilities, pain points (usually 1 internal user + 1 customer contact).
7. **Duration** – 5 / 15 / 30 / longer. Drives the number of guided steps (5 min ≈ 6–8, 15 min ≈ 10–12).
8. **Data volume** – Minimal ~5, **Standard 20–30 (default)**, Rich 50+ records per main table.
9. **Realism level 1–5** – 1 out-of-box · 2 OOB + Copilot & standard agents · 3 + custom workflows/approvals · 4 + integrations & predictive · 5 art of the possible.
10. **Features** – AI summaries, knowledge, Teams/Outlook/SharePoint, approvals, what-if, scoring, dashboards, mobile, other.

---

## PART B – DEMO SPECIFICATION (JSON)

Include: `metadata` (demo_id, client, industry, module, realism_level, duration), `branding` (primary/secondary/accent hex, brand notes), `personas`, `champion_scenarios`, `pain_points`, `golden_path_steps` (step, screen, action, user_sees), `sample_data` counts, `features`, `copilot_prompts` per screen, `microsoft_references` (learn.microsoft.com links), `build_notes`.

---

## PART C – REALISM BUILD STANDARD (mandatory)

### C1. Technical baseline
- **One self-contained `.html` file**, no external fonts/scripts/images/CDNs. Works offline by double-click. Target 150–250 KB.
- Font stack: `"Segoe UI", -apple-system, Roboto, sans-serif`, 14px base. Icons: **inline SVG, Fluent-style line icons** (1.25 stroke, 16px; 20px in header). Never emoji in product chrome.
- Architecture (vanilla JS):
  - `DB` – in-memory tables (accounts, contacts, cases/opportunities/work orders, activities, queue items, KB articles, emails, social profiles…), all **cross-linked by id**.
  - `S` – UI state (route, history, recent, selections, open panes, flyouts, demo progress).
  - `go(route)` / `back()` router; `render()` rebuilds shell; `renderSide()` refreshes only the side pane.
  - **One delegated click handler** using `data-act` attributes + an action map; `change`/`input` handlers for fields, filters and search (restore focus/caret after re-render).
  - Layer `<div id="layer">` for menus, dialogs, toasts, quick-create panels, global search.
- Large builds: write in parts (CSS → data/shell/grids → dashboards/charts → forms → Copilot/Teams/dialogs/events) and concatenate.

### C2. App shell (match the module's real app exactly)
- **Header bar** 48px, themed client colour: waffle (app launcher menu) · client wordmark · `Dynamics 365` · separator · app name (e.g. `Customer Service Hub`, `Sales Hub`) · right icons: Search (global search across tables), Lightbulb (tips), `+` (quick create menu: Activities / Records), Filter (advanced find), Settings, Help, **Bell with badge** (notifications pane), Feedback, user avatar initials (account menu with Sign out → home slide).
- **Site map (left nav)** 200px, grey `#f0f0f0`, selected item white with 3px blue left bar. Hamburger collapses to icons. Include **Home, Recent (expandable, auto-populated with records/views visited), Pinned**, then the module's real groups, e.g. Customer Service Hub: *My Work* (Dashboards, Activities) · *Customers* (Accounts, Contacts, Social Profiles) · *Service* (Cases, Queues) · *Insights* (Customer Service historical analytics, Knowledge analytics) · *Knowledge* (Knowledge Articles, Knowledge Search). Sales Hub: *My Work* (Sales accelerator, Dashboards, Activities) · *Customers* (Accounts, Contacts) · *Sales* (Leads, Opportunities, Competitors) · *Collateral* (Quotes, Orders, Invoices, Products, Sales Literature) · *Marketing* (Marketing Lists, Quick Campaigns) · *Performance* (Goals, Forecasts). Bottom **area switcher** (coloured square + area name + up/down chevron, menu of areas).
- **Right edge app side-pane strip** (46px): Teams chats icon, Copilot icon; active pane has blue bar. Copilot pane open by default (≈390px).
- Main canvas `#f5f5f5`; every component is a white card, 8px radius, subtle Fluent shadow.

### C3. Command bars (every page)
- White card under the header: **Back arrow** · (forms: record-set and open-in-new-window icons) · separator · commands with icon + label · split-button chevrons on dropdown commands · **⋮ overflow that is calculated from available width** (hidden commands move into the overflow menu) · **Share ▾** button on the right.
- Use the real command sets. Minimum lists:
  - **Grid (nothing selected)**: Show As ▾ · Show Chart · New / New Case · Delete · Refresh · Run Report ▾ · Email a Link ▾ · Visualize this view · Flow ▾ · Excel Templates ▾ · Export to Excel ▾ · Import from Excel ▾ · Create view.
  - **Grid (rows selected)** – bar changes: Edit · Assign · (entity actions e.g. Resolve Case, Cancel Case, Add to Queue, Merge Cases / Qualify, Disqualify) · Delete · Refresh · Email a Link · Flow · Share.
  - **Queue items selected**: Pick · Release · Route · Remove · Queue Item Details · Open.
  - **Case form (active)**: Save · Save & Close · Save & Route · Refresh · New · Resolve Case · Cancel Case · Assign · Add to Queue · Queue Item Details · Create Child Case · Do Not Decline · Email a Link · Delete · Flow · Word Templates · Run Report · Check Access · Process ▾ · Share.
  - **Resolved/closed record**: New · Reactivate · Refresh · Email a Link · Delete · Flow · Word Templates · Run Report · Check Access.
  - **Account/Contact form**: Save · Save & Close · New · Deactivate · Connect ▾ · Assign · Email a Link · Delete · Refresh · Check Access · Process · Flow · Word Templates · Run Report · Share.
  - **Email (draft)**: Send · Save · Save & Close · New · Insert Template ▾ · Insert Signature · Insert Knowledge Article · Attach File · Delete · Refresh · Flow · Word Templates. **Email (received)**: Reply · Reply All · Forward · Delete · Refresh · Convert To ▾ · Add to Queue · Assign · Queue Item Details.
  - **Dashboard**: Save As · New ▾ · Set As Default · Refresh All (interactive dashboards add Show/Hide Visual Filter · Show Global Filter · Switch to Tile View).
  - **Knowledge article**: Save · Save & Close · New · New From Template · Add to Queue · Refresh · Check Access · Process · View version history · Create major version.
- **Every command must do something plausible**: open a real dialog, a dropdown menu with realistic items, a quick-create panel, toggle a pane, or show a D365-style toast ("Your changes were saved.", "Exporting … your file will download shortly."). Never show "not implemented".

### C4. Views (grids)
- Card with **view title + chevron** → view selector menu: search box, entity group header, all system views with ✓ on current and *Default* marker, separator, *Manage and share views*. Switching view filters the data.
- Right side: **Edit columns** · **Edit filters** · **Filter by keyword** (live filtering).
- Column headers semibold with sort arrow on sorted column and ▾ menu (A to Z, Z to A, Filter by, Group by, Column width, Move left/right). Sorting works.
- Checkbox column + select-all; selected rows tinted `#ebf3fc`; **command bar swaps to the selection set**.
- Primary column = blue underlined link to the record; lookup columns link to related records; phone/email styled as links.
- Status reason as tinted pills (In Progress blue, On Hold pink, Waiting amber, Resolved green). Priority with coloured circular icon (High red ↑, Normal amber, Low green ↓). Origin with channel icon.
- Footer `Rows: N` (and selected count). Empty state: grey circle icon + "We didn't find anything to show here".
- **Show Chart** opens a chart pane beside the grid; **Visualize this view** opens a Power BI-style dialog.
- Queues view: queue picker dropdown under the title (`<All Queues>`, `<My Queues>`, each queue). Activities view: "Due: All" filter.
- Use the real column sets, e.g. Cases: Case Title, Case Number, Priority, Origin, Customer, Status Reason, Created On. Accounts: Account Name, Main Phone, Address 1: City, Primary Contact, Email (Primary Contact). Knowledge: Article Public Number, Title, Status, Creation Mode, Major/Minor Version, Modified On, Language.

### C5. Forms
- **Header card**: record title (20px semibold) + "- Saved" / "- Unsaved" (dirty tracking on any edit; Save / Ctrl+S clears and writes audit entries), entity name below, right-aligned header fields with dividers (e.g. Priority, Created On, Status, **Owner with avatar**), chevron opening a header flyout to edit them.
- **Business process flow bar** – render exactly like D365:
  - Blue block on the left: process name + "Active for N days" (green "Completed" when finished); grey track with left/right chevron buttons.
  - Stages evenly spaced on a thin line: **future** = hollow dark ring; **active** = blue ring with blue centre dot, bold label with duration `Identify (12 Min)` / `(3 D)`; **completed** = solid blue circle with white tick. Circles must be `flex:none` and perfectly round (24×24) – give the bar enough height (~52px) so nothing is squashed.
  - Clicking a stage opens a **flyout** (380px, under the stage, white tab behind the label): header "Active for 12 Min" / "Completed" / "Inactive" with dock + close icons; each step row = label · red `*` if required + grey ✓ when satisfied · control (lookup with entity icon, link, ✕ and 🔍; two-option dropdown "Mark complete / Completed"; option set). Footer: **Back** + **Next Stage** (last stage: **Finish**). Missing required steps show "Required fields must be filled in: …". Advancing logs audit history and re-opens the next stage's flyout.
  - Out-of-box processes (verify against the client's environment/screenshots):
    - **Phone to Case Process** (Case): Identify – Find Customer\*, Find Contact · Research – Assign to Others, Research Done\* · Resolve – Inform and Confirm\*.
    - **Lead to Opportunity Sales Process** (Lead/Opportunity): Qualify – Existing Contact?, Existing Account?, Purchase Timeframe, Estimated Budget, Purchase Process, Identify Decision Maker, Capture Summary · Develop – Customer Need, Proposed Solution, Identify Stakeholders, Identify Competitors · Propose – Identify Sales Team, Develop Proposal, Complete Internal Review, Present Proposal · Close – Complete Final Proposal, Present Final Proposal, Confirm Decision Date, Send Thank You, File De-brief.
    - **Knowledge article**: Author · Review · Publish.
- **Tabs** with blue 3px underline on the active tab, plus **Related ▾** (menu of related tables – selecting one adds and opens a new tab with an associated grid: Activities, Connections, Audit History, Queue Items, Knowledge Articles, SLA KPI Instances, Documents). **Form assist** button on the right.
- Every tab has real content. Case example: **Summary** (quick-view card + core fields | Copilot case summary + Timeline | productivity pane), **Details** (CASE DETAILS, ADDITIONAL DETAILS, SOCIAL DETAILS, APPLICABLE SLA, CONTACTS, DESCRIPTION), **Case Relationships** (Merged Cases, Child Cases, Associated Knowledge Records), **SLA** (SLA timers + SLA KPI Instances grid: Name, Status, Failure Time, Warning Time, Succeeded On, Active Duration, Elapsed Time).
- **Sections**: white cards, UPPERCASE semibold headings. **Field rows**: label · red `*` / 🔒 lock / ✨ AI-filled indicator · value box (`#f5f5f5`, border on hover). Lookups = entity icon + blue underlined link (opens the record) + ✕ + 🔍 (opens a lookup dropdown of real records grouped e.g. "Contacts – <Account>", "Other contacts", plus "New record"). Option sets are real `<select>`s. Read-only records render everything locked.
- **Quick-view card** at the top of Summary (Contact or Account): avatar, entity label, link, locked Company/Email/Phone with action icons.
- **Timeline**: header icons (+ create menu, bookmark, filter, list, refresh, ⋮), Search timeline, "Enter a note..." (expands to title/body + Add note), **Copilot Highlights** (collapsible bullets), "Recent" divider, entries newest first: "Modified on:", type line ("Email from: Emma Clarke · Received"), bold subject (opens the activity), 2-line preview, hover actions. Auto-posts read "Auto-post on Case <title>: <date> – Case created by … for Account …".
- **Productivity pane** (right column on case Summary) with vertical tool icons: Customer details (RECENT CASES + ENTITLEMENTS lists with Select all, paging), **Knowledge search** (pre-filled with the case title, results with Link / Copy link / Email content / pop-out, inline article reading, "Linked to this case"), **Similar cases** (Copilot, with resolution and similarity %).
- **Form notification banners**: read-only status, "This case is in the X queue and nobody is working on it [Pick]", "Case management agent filled … [Accept all]".
- Other forms built to the same standard: Account (Summary: ACCOUNT INFORMATION, ADDRESS, Timeline, Primary Contact quick view, CONTACTS subgrid, ACTIVE CASES; Details; Cases tab), Contact, Knowledge Article (Content with rich-text designer toolbar, Summary, Analytics), Email (From/To/Cc/Subject/Regarding with recipient chips, rich-text toolbar, contenteditable body), Activities.
- When a column is narrow (e.g. Copilot pane open), field labels must stack above values (CSS container queries) – never render collapsed/empty value boxes.

### C6. Dashboards
- Title with blue underline + chevron → **System Dashboards** menu listing the real dashboard names for the app (e.g. Customer Service: Connected Customer Service, Customer Service Manager, Customer Service Operations, Customer Service Performance, Customer Service Representative, Customer Service Representative Social, Knowledge Manager, My Knowledge Dashboard, Tier 1, Tier 2) – each switches layout.
- Default role dashboard = **list components** (title ▾, header actions, Filter by keyword, selectable rows, A–Z jump bar, "Rows: 1 - n of n", pager) **plus at least 6 charts** in white cards (title, subtitle = view name, refresh / view records / expand icons).
- Charts in inline SVG: donut with total in centre + legend, column with value labels and gridlines, multi-series line (created vs resolved), stacked column (by origin per day), horizontal bar, SLA gauge. Tooltips via `<title>`. Clicking a donut/column segment applies a **visual filter** to the lists (banner with "Clear filter").
- Interactive (Tier 1) dashboard: visual-filter chart row + **stream columns** of cards (priority · type · origin, contact link, avatar + title link, status, date).
- Insights pages: KPI tiles with trend vs previous period + charts, report tabs, date/queue/channel filter text.

### C7. Copilot side pane
- Header with Copilot logo (gradient SVG), new-conversation and close icons. Welcome state: large logo, "Hi <first name>, how can I help?", context line.
- **Suggested prompt chips that change with context** and reference the actual data, e.g. on a case: Summarise this case · What similar cases have been resolved? · How do I handle <issue>? · What's this customer's recent history? · Draft an email to the customer · Suggest resolution notes. On dashboards: What's in my queue right now? · Which cases are at risk of breaching SLA? · Summarise my open cases by priority. On accounts: Summarise this account · Show open cases · Who are the key contacts?
- Free-text box ("Ask a question… / to reference records") with keyword routing to the same answers and a graceful fallback.
- Answers: typing indicator (~1s), **grounded in the demo's own records** (links that open records), numbered **citations** to knowledge articles with a sources list, action buttons (e.g. "Link KA-01120 to case", "Open email draft"), footer "AI-generated content may be incorrect" + copy/thumbs.
- **Email drafting** in an email form: options *Empathize with feelings · Request more information · Resolve the problem · Custom* → draft with sources line → **Use text** inserts into the email body · regenerate · copy. Drafts reflect what has happened so far in the story (e.g. Teams outcome, linked KB).
- Copilot case summary card on the form + timeline Highlights also update as the story progresses.

### C8. Agents & integrations (by realism level)
- Level 2+: show standard agents where Microsoft ships them – e.g. **Case management agent** (form banner + ✨ indicators on fields it filled + timeline auto-post), customer intent / knowledge agents, Sales qualification agent.
- **Teams chats pane**: Linked chats for the record, suggested contacts with reasons, "New linked chat" (Copilot posts the record summary as the first message), scripted replies with typing indicator, a **SharePoint file card**, then a timeline entry "Teams chat linked".
- **Outlook/email**: emails are real activities on the timeline; incoming email opens read-only; sent emails update SLA (First Response) and activities.
- **Notifications**: in-app notification toast (top right, icon, title, body, primary + secondary button) + bell badge + notifications pane.

### C9. Dialogs & panels (real D365 wording)
- **Pick** (assign to me, "Remove the item from the queue after it is picked" checkbox) · **Assign** (Me / User or team) · **Add to Queue** · **Route** · **Queue Item Details** · **Resolve Case** (Resolution Type\*, Resolution\* with "Suggest with Copilot", Total Time 🔒, Billable Time, Remarks) · **Confirm Case Cancellation** · **Quick Create** side panel (slides in from the right, "Save and Close") · **Global search** dropdown grouped by table.
- Menus: white, 4px radius, Fluent shadow, ✓ for current item, group headers, separators; **flip upward** when near the bottom of the screen.
- Toasts: white card, coloured left border, icon, auto-dismiss ~3s.

### C10. Data realism
- Standard volume: ~12 accounts, ~16 contacts, ~25 cases (mix of Active/Resolved/Cancelled, owners, origins, priorities, status reasons), ~8 activities, ~8 queue items across 3–4 queues, ~9 knowledge articles, social profiles.
- Client-specific products, sites, routes, POs, delivery notes; customer organisations are **fictional** but plausible for the client's market. Use the client's locale (UK: `dd/mm/yyyy HH:mm`, £, UK phone formats).
- Real ID formats: `CAS-01847-F2R9K4`, `KA-01120`, account numbers. Users with initials avatars in consistent colours.
- One **hero record** drives the story (e.g. a case that arrives mid-demo by email + automatic record creation + routing rule), with a **prior similar record** that Copilot can find. Everything the story touches writes back: timeline, audit history, SLA, queue items, charts and counts update.

### C11. Story & presenter experience
- **Home slide** first: client wordmark on brand background, title, one-line narrative, persona cards, feature tags, "Sign in as <persona> ▶".
- A timed **event** brings the hero record in (~7s after the dashboard loads): notification toast, bell badge, highlighted row.
- **Demo guide = slim floating step bar** at bottom-centre (glassy dark pill ~720px × 48px, `backdrop-filter: blur`, never a large panel):
  - Left: step counter `4/11` (turns green ✓ when done). Middle: **current step title** + one-line hint (ellipsis). Right: ◀ / ▶ to preview previous/next steps, **Show me** (pulses the exact element to click), ⋯ menu (Jump to current step, Collapse, Restart demo).
  - Thin green progress line along the bottom edge. Collapses to a small `4/11` pill.
  - Steps **auto-complete** from real actions (pick, stage change, KB link, email sent, resolve…) and the bar advances automatically. The audience must be free to wander off-script.
- Optional closing slide mapping each pain point → outcome.

---

## PART D – QA CHECKLIST (run before delivery)
- [ ] Open in a browser at 1440–1920px wide: **zero console errors**.
- [ ] Walk the full golden path end-to-end via the demo guide; every step auto-completes.
- [ ] Click every site-map item, every tab on every form type, the Related menu, view selector, sort menu, overflow ⋮, Share, header icons, area switcher – each responds.
- [ ] Copilot: every suggested chip returns a grounded answer; email drafting inserts text.
- [ ] Teams linked chat completes and writes to the timeline.
- [ ] BPF circles are round, flyouts align, required-step validation fires, Finish completes the process.
- [ ] Narrow columns (Copilot pane open) stack field labels above values – no collapsed value boxes.
- [ ] Menus near the bottom open upward; dialogs centre; quick create slides in.
- [ ] Compare key screens against `reference/screenshots/<module>/` and fix any visual drift.
- [ ] Save the spec JSON next to the HTML; tell the user how to share (send the file, or host on GitHub Pages / an internal site – note public visibility of client branding).
