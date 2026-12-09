# d365-demo-builder
Interactive D365 demo generator with Teams &amp; Copilot integration

- **Skill:** [`.github/skills/d365-demo-creator/SKILL.md`](.github/skills/d365-demo-creator/SKILL.md) – 10-question wizard plus the realism build standard for single-file, clickable D365 demos. Copilot loads it automatically when this repo is open.
- **Reference template:** [`templates/service-scenarios/customer-service-hub-reference.html`](templates/service-scenarios/customer-service-hub-reference.html) (Flora Food Group – Customer Service Hub) and its [spec](templates/service-scenarios/customer-service-hub-reference.spec.json).
- **Screenshots:** `reference/screenshots/<module>/` – used to match real D365 layouts.
- **Example demos ("what good looks like"):** [`existing-demos/hisense/`](existing-demos/hisense/) – Hisense repair-journey click-through (with spec) and 5-minute client version.

> Use only the `d365-demo-creator` skill above. Older `d365-clickthrough-demo` / `d365-client-demo-builder` skills from Microsoft 365 Copilot are superseded.

## Getting started
1. `git clone https://github.com/gould6/d365-demo-builder.git`
2. Open the `d365-demo-builder` folder in VS Code.
3. In Copilot Chat (Agent mode) ask: *"Create a D365 demo for &lt;client&gt;"* – the wizard starts automatically.
4. Run `git pull` regularly to pick up skill and reference updates.
