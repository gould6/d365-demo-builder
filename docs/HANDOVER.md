# Mace Consult – Dynamics 365 Work Winning Demo: Handover

> **Purpose of this file:** give GitHub Copilot (or a colleague) everything needed to maintain and extend the Mace Consult click-through demo without the original Copilot chat history.
> Put this file in the repo root next to the HTML. Optionally copy the **Rules** section into `.github/copilot-instructions.md` so Copilot applies them automatically.

---

## 1. Context

| Item | Detail |
|---|---|
| Client | **Mace Consult** (Mace Group consultancy business, UK) |
| Our team | Avanade (with Accenture and Microsoft), BizApps pre-sales – Tim Gould |
| Demo goal | Show one connected work-winning lifecycle in Dynamics 365: upstream lead → qualification → pursuit readiness → Go/No-Go → Project Operations estimation and pricing → quote → submission → Close as Won → Oracle PPM project created |
| Format | Single self-contained **offline HTML file** (no build, no server, no external dependencies). Opens in Edge/Chrome. Shareable with the client to click through themselves |
| Demo customer | **Airports Group** (AIR-G001), Strategic account |
| Demo opportunity | **Terminal 3 Redevelopment – Client-side PMO & Commercial Advisory** (OPP-26-01482) |
| Persona | **Sarah Mitchell**, Client Account Director – Mobility (presenter plays her; also acts as approvers and Pursuit Lead in Teams) |
| Look and feel | Dynamics 365 Unified Interface / Fluent 2, themed with Mace purple top bar and the Mace logo |

### Source material
- Mace process map deck: [Mace_Consult_Connected_Work_Winning_Process_Map.pptx](https://avanade-my.sharepoint.com/personal/tim_gould_avanade_com/_layouts/15/Doc.aspx?sourcedoc=%7B349E58CC-AFD3-4F71-9CD0-4E451A9E314E%7D&file=Mace_Consult_Connected_Work_Winning_Process_Map.pptx&action=edit&mobileredirect=true&DefaultItemOpen=1)
- Proposed process deck: [Mace_Consult_Work_Winning_Process_Avanade.pptx](https://avanade-my.sharepoint.com/personal/tim_gould_avanade_com/_layouts/15/Doc.aspx?sourcedoc=%7B9BC98B82-EA25-4B3D-A15A-AA0CDC532F16%7D&file=Mace_Consult_Work_Winning_Process_Avanade.pptx&action=edit&mobileredirect=true&DefaultItemOpen=1)
- *Oct2026_Mace Consult Digital Blueprint_Work Winning Summary* PDF (v0.2 is password protected; v0.3 "unprotected" was used as context for the first build)
- Demo-prep sessions with Mace (Robert Galley, Chantelle Lai), 12 and 18 November 2026 – Teams meeting notes
- *Project Operations Screen shots.docx* – the OOTB Project Operations screens to replicate (price list, opportunity lines, quote revisions, quote summary, project summary/tasks, analysis, what-if)

---

## 2. Deliverables and links

### Demo HTML
| Version | Link | Notes |
|---|---|---|
| **v6 (current)** | [Mace_Consult_D365_Demo_v6.html](https://avanade-my.sharepoint.com/:u:/p/tim_gould/IQA-1HXuQ_abQpEuXMG3uVbMAYfVmghDs7dUBaiAm4rUKko) | What-if chart shows scenarios only; "Recent won opportunities" section on quote Summary and Pricing tabs |
| v5 (fallback) | [Mace_Consult_D365_Demo_v5.html](https://avanade-my.sharepoint.com/:u:/p/tim_gould/IQBjIbVaLE4eQaNaxq8ueWFNAXBJXj01wVD_Qh4hnFv8TAU) | Dependencies, subcontractor, Gantt arrows, allocation bars, global what-if sliders |

> When downloading from OneDrive/SharePoint use **Download**, not the preview. The real file is ~275 KB; a ~490 KB file is the SharePoint viewer wrapper, not the demo.

### Presenter material
| Item | Link |
|---|---|
| Presenter script (v5, 10 scenes, click / see / say) | [Mace_Consult_D365_Demo_Script_v5.docx](https://avanade-my.sharepoint.com/:w:/p/tim_gould/IQCsoIbdfylCR4ky694D5y7JAQ0r8GfsyqhwKo5JCUarba4) |
| One-page cheat sheet (41 steps) | [Mace_Consult_D365_Demo_Cheat_Sheet.docx](https://avanade-my.sharepoint.com/:w:/p/tim_gould/IQBt4jNf-am9Q7Eb_BXNiVrzAdpvF0zC6226aRYYK_k5DOA) |

### Slides (Avanade template style)
| Slide | Link |
|---|---|
| Agenda | [Mace_Agenda.pptx](https://avanade-my.sharepoint.com/:p:/p/tim_gould/IQAIX_TqGtLOQ6ugChBn-oc9AdaXwjgo418jp5McBOYkT3E) |
| Our understanding of requirements (8 needs + validate questions) | [Mace_Our_Understanding_of_Requirements.pptx](https://avanade-my.sharepoint.com/:p:/p/tim_gould/IQAVHhQUED71R5MtdMD_Vw3MAWHrRf-K4IUJFFiGGwB5OwM) |
| Microsoft agents mapped to Mace L1 stages (v2, current) | [Mace_Relevant_Microsoft_Agents_v2.pptx](https://avanade-my.sharepoint.com/:p:/p/tim_gould/IQDnZ2ZsoeqSQ5U7NLSrbZymAbds43MXHfaIDQzuxyq5qeU) |
| Microsoft agents (v1, generic lifecycle) | [Mace_Relevant_Microsoft_Agents.pptx](https://avanade-my.sharepoint.com/:p:/p/tim_gould/IQCGsWFBYMRtQZca6hR2QmYvAQoSISq-tuLMQ6coYmWlflI) |
| Demo flow: Opportunity to Project (wave) | [Mace_Demo_Flow_End_to_End.pptx](https://avanade-my.sharepoint.com/:p:/p/tim_gould/IQAaVxZFa4dGSo5HKKTfkaQGAdInSTpjggvMuaGey3qNdLs) |

Known slide caveats: Avanade/Microsoft logos are text/shape recreations (swap for official assets); persona photos on the flow slide are initials circles; agenda left image is cropped from a screenshot (lower resolution).

### Reusable skill
A Copilot skill `d365-clickthrough-demo` was packaged (`skill.zip`) containing `SKILL.md`, `references/ui-patterns.md`, `assets/starter.html`, `assets/example_storyboard.json`, `scripts/test_clickpath.py` (Playwright click-path tester) and `scripts/build_guides.js` (script + cheat sheet generator). It is **not yet updated** with v6 or module-specific screen catalogues (Customer Service, Field Service, Customer Insights). See section 10.

---

## 3. Business process flow (opportunity)

Stages in the HTML (`STAGE_NAMES`):

| # | Stage | Exit gate (enforced by a D365-style dialog) |
|---|---|---|
| 0 | **Qualify** | Bid grade validated (or overridden) by Account Director |
| 1 | **Capture & Plan** | All 5 Pursuit Readiness assessments submitted and readiness confirmed |
| 2 | **Go/No-Go** | Pursuit Lead records **GO** (stage is completed by the decision) |
| 3 | **Project Estimation** | – (project, WBS, pricing, opportunity lines auto-created on entry) |
| 4 | **Propose** | Quote activated, then **Submit Opportunity** completes the stage |
| 5 | **Submitted** | Outcome recorded via **Close as Won** / Close as Lost |

On win the BPF shows **Finished**, the record becomes read-only ("Read-only: This record's status: Won").

Mace's own L1 stages (used on the agents slide, not in the HTML BPF):
`0. Market Intel & Account Origination · 1. Prospect & Lead Creation · 2. Capture & Pursuit Planning · 3. Pursuit Readiness & Qualification · 4. Go / No-Go & Approvals · 5. Bid Process & Submission`

---

## 4. Click path (golden path)

1. **Dashboard** loads; HubSpot "new opportunity" toast after ~1.5s → Dismiss.
2. Left nav **Accounts** → *My Active Accounts* list → **Airports Group** → account record → highlighted **NEW** opportunity.
3. **Qualify**: Origin System dropdown; Product Price List lookup; Documents shows only `00 Source Files (HubSpot)`; Integration & Traceability card; **Opportunity Assessment** tab → **Validate grade** → Gold bid folder template (01–10) created → Qualify stage › **Next Stage**.
4. **Capture & Plan**: AI pre-populated Pursuit Readiness (5 sections × 2 questions, 1–5) → edit an answer → **Submit** → Team readiness view → Helen Carter **Nudge in Teams** (auto-submits after ~2.5s) → **Confirm progression to Go/No-Go** → **Move to Go/No-Go**.
5. **Go/No-Go**: approvals auto-requested (Legal 24h, Compliance 24h, CWG 48h SLA with live countdown); auto-populated GNG form with source tags → Teams toast **Open in Teams** → **Approve** ×3 → as Pursuit Lead **GO** → close Teams → **Move to Project Estimation**.
6. **Project Estimation**: lands on **Opportunity Lines** (Fixed Price mobilisation + T&M programme delivery). Optional: Product Price List link → Role prices / Role price markups / Category prices → **←**. Stage › Next Stage.
7. **Propose**: **Quotes** tab (Rev 0–2 Closed, Rev 3 Draft) → open Rev 3 → Summary (Gross margin vs **Margin threshold 25%**, project lines, monthly breakdown, recent wins) → project link → Project Summary (long description) → **Tasks** (Grid, Timeline, People, Board, Charts, Assignments) and other tabs → **←** → Analysis → **What-if analysis** → open a scenario → drag sliders → Reset / **Apply to quote** → **Activate quote** → returns to opportunity **Opportunity Lines** with *Active Quote – Linked* card.
8. **Submit Opportunity** dialog (date, method, tender ref, approver, 3 checks, notes) → stage **Submitted**.
9. **Close as Won** dialog (Status Reason, Win Reason – required, Date Won, Actual Revenue, Win Notes) → read-only Won → ~2.6s later Oracle PPM project **PRJ-UK-270118** + contract **CON-UK-27-0118** written back with the **real current timestamp**.
10. Left nav **Dashboards** → title dropdown → **Win/Loss & Margin Analysis**.

Reset at any time: **Shift + Alt + R** or the ↻ icon on the right strip (browser refresh also resets).

---

## 5. Design rules and decisions (do not regress)

These came from Tim's review feedback across iterations. Treat as requirements.

### Navigation and realism
- Must look and behave like D365 (Unified Interface / Fluent 2). Realism beats decoration.
- Every record has the native **← back arrow** as the first command-bar button (history stack `S.hist`, `go()` / `goBack()`). **No custom "Return to…" buttons.**
- Left nav **Accounts** opens the *My Active Accounts* **list view**, not the record.
- Lookups (Account, Product Price List, Project, Quote, Opportunity) are clickable links.
- Sub-tabs/views on a record need no extra "next" buttons – presenter clicks tabs from the script.
- Out-of-scope clicks show a toast ("outside the scope of this demo"), never break.
- Demo tip pill bottom-left shows next click per state, with **Hide ✕**.
- No emoji in UI (render as boxes on some machines).
- UK formats: dd/mm/yyyy, £, en-GB.

### Opportunity form layout (Summary tab)
- Left column: **Opportunity Information** then **Pursuit Details** directly beneath.
- Middle column: Up next → **Documents** → Timeline.
- Right column: Opportunity Assessment → Pursuit Readiness (from stage 1) → Sales Team → **Integration & Traceability** (bottom right).
- **Product Price List** lookup visible on the opportunity throughout.
- Copilot pane auto-opens the first time the opportunity is opened, with scenario prompts (e.g. "Show me a summary of this opportunity").

### Documents (SharePoint)
- Before qualification: only `00 Source Files (HubSpot)` with 4 source files.
- Validating the grade creates the **Gold bid template**: `01 Customer Provided Files`, `02 Clarifications & Correspondence`, `03 Capture & Win Strategy`, `04 Pursuit Readiness & Go-No-Go`, `05 Technical Response`, `06 Commercial & Pricing`, `07 CVs & Credentials`, `08 Legal & Contract`, `09 Submission (Final)`, `10 Post-Submission & Debrief`. Files appear in folders as the story progresses.

### Integration & Traceability card
- Upstream is **generic**: *Source System* (HubSpot), *Source System Reference ID* (1849227731), *Source Last Synced*.
- Downstream is **Oracle-specific**: Oracle Customer Account, Oracle PPM Project No., Project Name, Project Status, Contract No., **Oracle Last Synced**.
- Oracle fields stay empty until **Close as Won** (not after Go/No-Go). Then populate with spinner → value, using **the real current date/time**.

### Assessment, readiness, Go/No-Go
- Assessment: Winnability 74 / Desirability 86 / Deliverability 71 → 77/100 Gold. Validate or Override (override logs reason).
- Pursuit Readiness sections: Client insight, Solution, Commercials, Delivery, Risk and compliance. AI suggestion + rationale per question; edited answers outlined.
- Team readiness: gauge, heat-map per member, submission status, AI observations.
- Go/No-Go approvals via **Teams adaptive cards** with Approve/Reject, auto-updating D365; "Viewing as" switcher; final decision by Pursuit Lead (James Okafor).

### Project Operations (show near-OOTB)
- Price list tabs: General, Role prices, Role price markups, Category prices, Material prices, Territory Relationships, Related.
- Quotes tab shows **multiple revisions**; only the Draft is opened.
- Quote Summary: **Margin threshold (%) = 25** tile next to Gross margin; gross margin turns **red below threshold** everywhere.
- Quote tabs: Summary, Line details, Pricing (discount/fee), Analysis (charts), What-if analysis, General, Related.
- **Recent won opportunities – Airports Group** section (5 rows: project, billing method, total amount, total cost, gross margin as sold, actual margin if known) on quote **Summary** (under Monthly breakdown) and **Pricing** (under Pricing/Adjustments). (v6)
- What-if chart shows **only created scenarios** – no "Current quote" bars. (v6)
- What-if pop-up: **one global Proposed quantity slider (−50%…+50%) and one Proposed sales price slider (−30%…+30%) at the top**; per-line typed inputs; green ▲ / red ▼ deltas; Apply to quote; Reset values.
- **Activate quote** returns to the opportunity **Opportunity Lines** tab showing the linked active quote.
- Project record tabs: Summary, Tasks, Team, Resource Assignments (Deprecated), Resource Reconciliation, Time Phased Estimates, Tracking, Sales, Task Billing Setup, Estimates, Risks, Calendar, Related. Summary **Description must be a full paragraph** (Copilot builds the WBS from it).
- Tasks › Grid: **Depends on** column (e.g. `7FS`, `+2`); **Assigned to** shows initials + name when one resource, circles only when several; generic resources = dashed "G"; **subcontractor** = square avatar + "Subcontractor" tag (Skyline Aviation Advisory Ltd).
- Tasks › Timeline: Gantt with **dependency arrows** (primary predecessor only, skipped if > 9 rows apart for readability) and resource initials at end of bars.
- Tasks › People: **allocation bar** under each resource name (amber > 85%, red "Over" > 100%).

### Submission and close
- Formal **Submit Opportunity** step closes Propose; stage → **Submitted**.
- Close as Won requires a submitted opportunity; Win Reason mandatory.

---

## 6. Data model (key values)

| Item | Value |
|---|---|
| Price list | Mace UK Advisory Rates 2027 |
| Contracting unit | Mace Consult UK Advisory |
| Client budget | £5,000,000 |
| Margin threshold | 25% |
| Roles (price/cost £/h) | Programme Director 210/125 · Senior PM 170/104 · PM 135/84 · Commercial Manager 155/96 · Cost Manager 125/78 (generic) · Planner 115/72 · Risk Manager 130/82 (generic) · PMO Analyst 85/54 · Airside Operations Specialist 175/128 (subcontractor) |
| WBS | 6 phases, 27 tasks, 01/06/2027 – 31/05/2030 |
| Quote (no what-if) | ≈ £4.86m, gross margin ≈ 37.1% |
| Quote ID | QUO-01482-R3 |
| Project | PRJ-01482 (D365) / PRJ-UK-270118 (Oracle PPM, on win) |
| People | Sarah Mitchell, James Okafor (Pursuit Lead), Priya Raman (Bid Manager), Tom Whitfield (Pricing), Dr. Helen Carter (Technical Lead), Hannah Price (Legal), Daniel Reeves (Compliance), Marcus Bell (CWG), Aisha Khan (Marketing) |

All values are **fictional** apart from the client name. All totals, margins, what-if results, dashboards and Copilot answers are **computed from one data model** (`qCalc()`), so they always reconcile – keep it that way.

---

## 7. Code structure (single HTML)

- `<style>` – all CSS (brand tokens in `:root`: `--mace-purple #6E2C80`, `--mace-teal #00879B`, `--mace-pink #E5195E`).
- `<script>` sections, in order:
  - Icons (`P`, `I()`), `CP_LOGO`, `MACE_LOGO` (base64 PNG).
  - Data constants: `ACCOUNTS`, `ACC_OPPS`, `MY_OPPS`, `TEAM`, `ASSESS`, `SECTIONS`, `PRA_*`, `APPROVERS`, `PPM`, `SRC`, `ROLES`, `PHASES`, `WBS`, `DEPS`, `EXTRA`, `EXPENSES`, `QUOTE_REVS`, `SCENARIOS0`, `WL`, `RECENT_WON` (v6).
  - State: `S0()` factory and `let S`. Everything that changes lives in `S`; `resetDemo()` = `S=S0()`.
  - Views: `renderDash`, `renderWL`, `renderAccs`, `renderAcc`, `renderOpp` (+ `oppSummary`, `assessTab`, `praTab`, `gngTab`, `oppLinesTab`, `oppQuotesTab`, `docsGrid`, `integrationCard`), `renderQuote` (+ `qSummary`, `qLines`, `qPricing`, `qAnalysis`, `qWhatIf`, `qGeneral`, `recentWonCard`), `renderProj` (+ `pjSummary`, `pjTasks`→`tGrid`/`tTimeline`/`tPeople`/…), `renderPL`.
  - Interactions: `go`, `goBack`, `nextStage` (gates), `acceptGrade`, `submitPra`, `nudge`, `respond`, `decide`, `openScenario`/`wifGlobal`/`wifSet`/`wifApply`, `activateQuote`/`doActivate`, `openSubmit`/`doSubmit`, `closeOpp`/`doClose`.
  - Copilot: `CP` (prompts per view), `R` (answers computed from state), `cpRender`, `ask`.
  - `render()` – central re-render; `GUIDE` – demo tip text.
- Charts are hand-built SVG (`lineChart`, `groupedBars`, `hBars`). No libraries.

### Editing tips
- Make surgical edits; keep the file self-contained (no CDN, no fetch).
- After any change: open in browser at **1366px and 1600px**, run the full golden path, check console for errors.
- Save a **new version** (`_v7.html`) – never overwrite the previous one.
- Optional automated test: Playwright script that clicks the golden path (selectors like `button:has-text("Validate grade")`, `.bpf .stage >> nth=0`, `#teams button:has-text("Approve")`, `#co-rsn`).

---

## 8. Outstanding / next tweaks

- [ ] **Quote › Summary › Monthly breakdown chart**: limit to **1 year (to October 2027)** with **month labels on the x-axis** (requested, not yet done). Function: `qSummary()` → `monthly()` / `lineChart()` (currently 36 months from Jun 2027, labels every 3rd month).
- [ ] Update script/cheat sheet for v6: mention Recent won opportunities in Scene 7; What-if now shows two scenarios.
- [ ] Requirements not yet shown in the demo (from 18 Nov feedback): separate commercial vs risk/compliance ratings overlaid; RAG-driven workflow; re-approval on material change; Pink/Red/Gold bid gates; populating client Excel pricing templates; sold-vs-delivered closed loop beyond the dashboard.
- [ ] Swap text logos on slides for official Avanade/Microsoft assets.

---

## 9. Microsoft agents positioning (for slides/talk track)

| Agent | Mace stage | Use |
|---|---|---|
| Sales Research Agent | 0 Market Intel | Target accounts using pipeline, win history, margin by client |
| Sales Qualification Agent | 1 Prospect & Lead | Triage HubSpot / portal signals |
| Recommended Actions Agent | 2 Capture & Planning | Next actions on pursuits |
| Sales Opportunity Agent | 2–4 | Risk early warning before readiness / Go/No-Go |
| Copilot in Project Operations | 5 Bid & Submission | Generate WBS from description |
| Sales agent in M365 Copilot | All | Work from Outlook/Teams |

Considered, not prioritised: Sales Close Agent (high-velocity deals; being replaced by Sales Development agent – no new instances from 30 Sep 2026); Project Operations Time Entry / Expense / Approvals agents (preview; delivery stays in Oracle). Mace-specific steps (assessment, readiness, GNG brief) = custom Copilot Studio agents.
References: [Dynamics 365 Sales documentation](https://learn.microsoft.com/en-us/dynamics365/sales/) · [Dynamics 365 Project Operations documentation](https://learn.microsoft.com/en-us/dynamics365/project-operations/) · [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/). Check GA/preview status before committing.

---

## 10. Extending to other scenarios (skill roadmap)

Plan agreed: build a catalogue of categorised screenshots per module and convert each into a written screen spec in the skill (`references/<module>.md`) plus small thumbnails.

Priority screens:
- **Customer Service**: workspace (multi-session), case form, timeline, queues, knowledge pane, SLA timer, Omnichannel conversation, Copilot case summary/draft.
- **Field Service**: work order form/list, Schedule Board (daily/hourly), booking, resource availability, incident types/service tasks, mobile app, customer assets, inventory/PO.
- **Customer Insights – Journeys**: journey designer, segment builder, email editor, triggers, analytics, preference centre.
- **Customer Insights – Data**: unified profile, measures, segments, unification, predictions.
- **Sales gaps**: lead form, Sales accelerator, forecast grid, sequences, Copilot in Sales.

Naming: `CS_Case_Form_Summary.png`, `FS_ScheduleBoard_Daily.png`, `CIJ_Journey_Designer.png`. Send one module per batch (10–20 images) with one line of context each.

---

## 11. Rules for GitHub Copilot (copy to `.github/copilot-instructions.md`)

```
- This repo contains a single-file offline HTML demo that imitates Microsoft Dynamics 365. Keep it self-contained: no external libraries, CDNs or network calls.
- Prioritise realism to D365 Unified Interface / Fluent 2. Never add custom navigation buttons; use the existing ← back arrow history (go/goBack).
- All state lives in S (factory S0). All numbers derive from qCalc() and the data constants – never hard-code computed totals.
- Every user action should add a timeline entry via addTL().
- Oracle PPM fields only populate on Close as Won, using the real current timestamp (nowStamp()).
- Gross margin turns red below THRESH (25%) everywhere it is shown.
- UK formats (dd/mm/yyyy, £). No emoji in the UI.
- Apply only the requested change; do not restyle or refactor other screens.
- Save as a new version file (_vN+1.html) and test the full golden path at 1366px and 1600px with no console errors.
```
