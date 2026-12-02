# D365 Demo Creator Skill

> **Purpose**: Interactive wizard to generate realistic, customizable Dynamics 365 demo specifications that you can build as single-file offline HTML demos, tailored to any scenario, module, and realism level.

---

## 🎯 START HERE: Quick Start

This skill guides you through building a D365 demo in 10 questions. It will:
1. Understand your business goal
2. Identify key scenarios and pain points
3. Suggest the right D365 module(s)
4. Research your client branding/colors
5. Define personas, duration, and realism level
6. Recommend AI agents and custom features
7. Output a **demo specification** ready to build

**Output**: A detailed demo spec (JSON/YAML) with all data, screens, workflows, and Copilot prompts needed to generate a single `.html` file.

---

## 🧙 THE WIZARD: 10-Question Flow

### Question 1: What Are You Trying to Achieve?

**Prompt:**
> "Let's start with the big picture. In 1-2 sentences, what's the business goal for this demo? For example: 'Show how to streamline customer service case resolution' or 'Demonstrate AI-powered lead scoring for a telco sales team'."

**What we're capturing**: The core value prop so we tailor everything around it.

**Expected answer**: 1-2 sentences describing the business outcome or capability you want to highlight.

---

### Question 2: Champion Scenarios & Hit Themes

**Prompt:**
> "Great. Now, what are the **key scenarios or business outcomes** you want to showcase? Examples: 'lead conversion workflow', 'case prioritization', 'resource forecasting', 'approval automation', 'AI-generated summaries'. List 2-5 main themes."

**What we're capturing**: Specific workflows, decisions, or capabilities the demo needs to illustrate.

**Expected answer**: 2-5 key scenarios (e.g., "New account creation → automatic lead scoring → opportunity qualification").

---

### Question 3: Pain Points & Challenges

**Prompt:**
> "What pain points or challenges is this demo addressing? For example: 'manual data entry', 'case SLA breaches', 'lost deal visibility', 'resource conflicts'. List the top 3."

**What we're capturing**: The problems the demo solves, so we can emphasize those in the user journey.

**Expected answer**: 3 key pain points.

---

### Question 4: Which D365 Module?

**Prompt:**
> "Which D365 module will the **majority** of this scenario be covered by? Options:
> - **Sales** (leads, accounts, opportunities, quotes, forecasting)
> - **Customer Service** (cases, queues, knowledge, timelines, SLAs)
> - **Field Service** (work orders, schedule board, resources, mobile)
> - **Contact Center** (omnichannel, conversations, agent workspace)
> - **Project Operations** (projects, tasks, resources, costing)
> - **Cross-module** (e.g., Service + Field Service for a complex workflow)
>
> If cross-module, which is primary?"

**What we're capturing**: The main hub so we know which screens and workflows to build.

**Expected answer**: One primary module, plus any supporting modules.

---

### Question 5: Client Name & Industry

**Prompt:**
> "What's the **client name** and **industry** for this demo? Examples: 'Acme Corp (Healthcare)', 'TechFlow Ltd (Financial Services)', 'Global Logistics Inc (Transportation)'."

**What we're capturing**: Client context so we can:
- Research their corporate branding (colors, logos)
- Find relevant industry-specific scenarios
- Use realistic company data

**Expected answer**: Company name and industry.

**[INTERNAL ACTION]**: Research the company's branding:
- Search for official website, brand guidelines
- Extract primary colors, secondary colors, logo
- Note brand personality (formal/casual, modern/traditional)
- If company is fictional: suggest realistic color palettes based on industry (e.g., healthcare = blues/greens, fintech = dark/accent, retail = warm tones)

---

### Question 6: Persona & Role

**Prompt:**
> "Who's the **primary persona** in this demo? Describe:
> - **Name & Job Title** (e.g., 'Sarah, Sales Director')
> - **Key responsibilities** (e.g., 'manages sales team, owns forecast')
> - **Pain points in their role** (e.g., 'spends 2 hours daily updating records')
>
> Optional: If multiple personas (e.g., handoff between roles), list those too."

**What we're capturing**: The user journey so we can build realistic interactions, approvals, and workflows.

**Expected answer**: 1-3 personas with roles and responsibilities.

---

### Question 7: Demo Duration

**Prompt:**
> "How long should this demo run? This helps us scope the number of screens and interactions.
> - **5 min**: Quick highlight (5-8 screens, happy path only)
> - **15 min**: Standard demo (10-18 screens, main flow + 1-2 options)
> - **30 min**: Detailed walkthrough (15-30 screens, full workflows + details)
> - **Longer**: Comprehensive scenario (30+ screens, multiple paths)
>
> Pick one or give a custom duration."

**What we're capturing**: Scope so we know how many steps, screens, and branches to include.

**Expected answer**: Duration in minutes.

---

### Question 8: Sample Data Volume

**Prompt:**
> "How much sample data should we generate?
> - **Minimal** (~5 records): Dashboard looks sparse but focused on the key record
> - **Standard** (~20-30 records): Lists look realistic and full, dashboards have context (default)
> - **Rich** (50+ records): Complex filtering, search, and reporting scenarios
>
> Default is ~20-30. What do you prefer?"

**What we're capturing**: How full/real the demo should feel.

**Expected answer**: Data volume or accept default.

---

### Question 9: Realism Level

**Prompt:**
> "On a scale of 1–5, how ambitious should this demo be?
>
> **Level 1 (Out of Box)**: Vanilla D365 Unified Interface, standard workflows, realistic working app. No custom UI or AI agents—looks like D365 today.
>
> **Level 2 (Out of Box+)**: D365 as-is, plus a few smart Copilot prompts and standard agents (e.g., Sales qualification agent).
>
> **Level 3 (Moderate Enhancement)**: D365 + custom workflows, approval automation, Copilot case summaries, what-if analysis.
>
> **Level 4 (Advanced)**: Custom agents, AI-powered analytics, predictive scoring, integrations with Cowork (Teams, Outlook, SharePoint context in D365).
>
> **Level 5 (Art of the Possible)**: Full wow factor—custom UI, agentic workflows, real-time data from multiple sources, Cowork context-aware actions, advanced AI.
>
> Which level (1–5)?"

**What we're capturing**: How much customization and 'wow factor' to include.

**Expected answer**: Number 1-5.

**[INTERNAL ACTION]**: Based on level + scenario, suggest appropriate features:
- **Level 1**: Standard forms, grids, navigation, basic Copilot prompts
- **Level 2**: + Copilot prompts with agent suggestions
- **Level 3**: + Custom workflows, approval cards, what-if scenarios, Copilot summaries
- **Level 4**: + Integrations with Teams/Outlook/SharePoint context, predictive scoring, custom agents
- **Level 5**: + Full agentic workflows, Cowork integration, real-time insights, advanced customization

---

### Question 10: Specific Customizations & Features

**Prompt:**
> "Based on your champion scenarios, would you like any of these? (Select all that apply, or describe custom needs)
>
> - **Approval Workflows** (Multi-step approvals via Teams adaptive cards)
> - **What-if Analysis** (Scenario testing, sliders, impact modeling)
> - **AI Summaries** (Copilot-generated case/opportunity summaries)
> - **Predictive Scoring** (Lead scoring, opportunity health, case complexity)
> - **Knowledge Integration** (Knowledge articles, AI search suggestions)
> - **Resource Forecasting** (Availability, allocation, capacity planning)
> - **Integrations** (Teams chat, Outlook context, SharePoint docs, Cowork)
> - **Custom Dashboards** (Analytics, KPI tracking, what-if charts)
> - **Mobile/Responsive** (Optimize for tablets/phones)
> - **Other** (Describe your specific need)"

**What we're capturing**: Exact features to build.

**Expected answer**: Selected features or custom description.

---

## 📋 DEMO SPECIFICATION OUTPUT

Once all 10 questions are answered, generate a **Demo Specification** in this format:

```json
{
  "metadata": {
    "demo_id": "DEMO-[CLIENT-ABBREV]-[DATE]",
    "client_name": "...",
    "industry": "...",
    "module_primary": "...",
    "module_supporting": ["..."],
    "created_date": "...",
    "realism_level": "1-5",
    "demo_duration_min": "..."
  },
  "branding": {
    "primary_color": "#...",
    "secondary_color": "#...",
    "logo_url": "...",
    "brand_notes": "..."
  },
  "personas": [
    {
      "name": "...",
      "role": "...",
      "responsibilities": "...",
      "pain_points": "..."
    }
  ],
  "champion_scenarios": ["...", "..."],
  "pain_points": ["...", "..."],
  "golden_path_steps": [
    {
      "step": 1,
      "screen": "Dashboard / List View",
      "action": "...",
      "user_sees": "...",
      "screen_specs": "..."
    }
  ],
  "sample_data": {
    "accounts": 20,
    "contacts": 25,
    "opportunities": 15,
    "cases": 12,
    "other": "..."
  },
  "features": {
    "approval_workflows": true/false,
    "what_if_analysis": true/false,
    "ai_summaries": true/false,
    "predictive_scoring": true/false,
    "knowledge_integration": true/false,
    "resource_forecasting": true/false,
    "teams_integration": true/false,
    "custom_features": ["...", "..."]
  },
  "copilot_prompts": [
    {
      "screen": "Account form",
      "suggested_prompts": [
        "Show me the opportunity pipeline for this account",
        "What's the account health?"
      ]
    }
  ],
  "microsoft_references": [
    {
      "feature": "...",
      "docs_link": "...",
      "relevance": "..."
    }
  ],
  "build_notes": "..."
}
