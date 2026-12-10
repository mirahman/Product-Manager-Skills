<a id="pmskills"></a>

# Product Manager Skills: Claude Umbrella Edition

![Sub-skills](https://img.shields.io/badge/sub--skills-79-informational?style=flat-square) ![Workflows](https://img.shields.io/badge/workflows-9-informational?style=flat-square) ![Claude skill](https://img.shields.io/badge/Claude-one--file%20skill-5C4EE5?style=flat-square) [![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey?style=flat-square)](LICENSE) [![Upstream](https://img.shields.io/badge/upstream-deanpeters%2FProduct--Manager--Skills-blue?style=flat-square)](https://github.com/deanpeters/Product-Manager-Skills)

```text
╔════════════════════════════════════════════════════════════════════╗
║                                                                    ║
║   PRODUCT MANAGER SKILLS  ·  CLAUDE UMBRELLA EDITION               ║
║                                                                    ║
║   1 core skill  ·  79 sub-skills  ·  9 workflows                   ║
║   From idea to market analysis, PRD, design and prototype          ║
║                                                                    ║
║   Built on Dean Peters' library  ·  CC BY-NC-SA 4.0                ║
╚════════════════════════════════════════════════════════════════════╝
```

**The complete Product Manager Skills library as one Claude skill: 79 proven PM frameworks and 9 guided workflows, extended with UI design, interactive prototyping and market analysis.**

> **Credit.** This is Mizanur Rahman's fork of [Dean Peters' Product Manager Skills](https://github.com/deanpeters/Product-Manager-Skills). The 77 original frameworks and 6 original workflows are Dean Peters' work. This fork packages them as a single Claude skill and adds two sub-skills and three workflows, listed below as **(new)**. Same licence: CC BY-NC-SA 4.0.

**Download the skill:** [`claude-umbrella/dist/product-manager-skills.skill`](claude-umbrella/dist/product-manager-skills.skill) · **Install guide and build details:** [`claude-umbrella/`](claude-umbrella/README.md)

---

## How It Is Organised

```text
product-manager-skills            ← the core skill (one file to install)
├── SKILL.md                      ← router: index of every workflow and sub-skill
├── workflows.md                  ← 9 workflows that chain sub-skills end to end
└── skills/
    ├── problem-statement/        ← a sub-skill: GUIDE.md, template.md, examples.md
    ├── prd-development/
    ├── ui-design/
    └── … 79 sub-skills in 12 groups
```

| Layer | What it is | How it is used |
|---|---|---|
| **Core skill** | `product-manager-skills`, the one file you install in Claude | Claude reads only its short index first, then opens just the sub-skill or workflow the request needs, so a large library stays fast |
| **Sub-skills** | 79 single frameworks, each a complete guide with a template and worked examples | Ask by name (“use positioning-statement”) or describe the job (“write a problem statement”) |
| **Workflows** | 9 multi-step journeys that chain sub-skills and carry each output into the next step | Type the workflow as a slash command, for example `/idea-to-product`, or ask for it in plain words |

---

## Workflows

| Workflow | What it does | Chains these sub-skills | You get |
|---|---|---|---|
| [`/discover`](commands/discover.md) | Run a structured discovery flow from problem framing through opportunity mapping and validation planning. | `discovery-process`, `problem-framing-canvas`, `discovery-interview-prep`, `opportunity-solution-tree`, `pol-probe-advisor` | Discovery plan; Prioritized assumptions; Validation experiment backlog |
| [`/leadership-transition`](commands/leadership-transition.md) | Guide PM to Director to VP/CPO transition planning with role-fit diagnostics and onboarding guidance. | `altitude-horizon-framework`, `director-readiness-advisor`, `vp-cpo-readiness-advisor`, `executive-onboarding-playbook` | Transition diagnosis; Role-readiness plan; 30-60-90 leadership actions |
| [`/plan-roadmap`](commands/plan-roadmap.md) | Turn strategy and validated opportunities into a sequenced roadmap with clear tradeoffs. | `roadmap-planning`, `epic-hypothesis`, `prioritization-advisor`, `user-story-mapping`, `epic-breakdown-advisor` | Prioritized roadmap; Epic hypotheses; Release slices and sequencing rationale |
| [`/prioritize`](commands/prioritize.md) | Select what to work on next using the right prioritization method for your context. | `prioritization-advisor`, `feature-investment-advisor`, `acquisition-channel-advisor`, `finance-based-pricing-advisor`, `recommendation-canvas` | Ranked options; Decision rationale; Explicit tradeoffs and follow-up actions |
| [`/strategy`](commands/strategy.md) | Build product strategy from positioning through opportunity and roadmap decisions. | `product-strategy-session`, `positioning-workshop`, `problem-statement`, `opportunity-solution-tree`, `roadmap-planning` | Strategy narrative; Core strategic choices; Sequenced roadmap direction |
| [`/write-prd`](commands/write-prd.md) | Create a decision-ready PRD by chaining problem framing, requirements definition, and story scaffolding. | `prd-development`, `problem-statement`, `proto-persona`, `user-story`, `user-story-splitting` | Structured PRD; Core personas and requirements; Initial implementation-ready stories |
| [`/design-ui`](claude-umbrella/extras/workflows/design-ui.md) **(new)** | Turn a PRD, user stories or an idea into designed pages and app screens with traceability to user needs. | `ui-design`, `user-story-mapping`, `proto-persona`, `positioning-statement` | Screen inventory traced to stories; Key flows and per-screen specs; Visual mockup (design canvas or HTML) |
| [`/prototype`](claude-umbrella/extras/workflows/prototype.md) **(new)** | Turn a design, PRD or user stories into a clickable, interactive prototype with a usability test script. | `ui-design`, `interactive-prototype`, `discovery-interview-prep` | Learning goals and prototype scope; Interactive HTML prototype (shareable link where publishing is available); Usability test script |
| [`/idea-to-product`](claude-umbrella/extras/workflows/idea-to-product.md) **(new)** | Go from a Lean Canvas or one-line idea to a problem statement, persona, market analysis, PRD, story map, designed screens and an optional prototype in one guided run. | `problem-statement`, `proto-persona`, `market-landscape-scan`, `tam-sam-som-calculator`, `competitive-research-snapshot`, `positioning-statement`, `prd-development`, `user-story`, `user-story-mapping`, `ui-design`, `interactive-prototype` | Problem statement and proto-persona; Market analysis (landscape, market size, competitors); Positioning statement; MVP PRD; Story map with top MVP stories; Designed screens; Optional clickable prototype |

### Featured: `/idea-to-product`

The full journey from a Lean Canvas or a one-line idea to something you can click, in one guided session:

1. **Frame**: problem statement and proto-persona
2. **Market analysis**: landscape, TAM/SAM/SOM and top competitors, with sources or labelled assumptions (a lite mode fits live demos)
3. **Position**: positioning statement grounded in the real alternatives
4. **Specify**: MVP PRD that includes a Market Analysis section
5. **Slice**: story map, MVP line and top stories with Gherkin acceptance criteria
6. **Design**: pages and app screens traced to the stories
7. **Prototype** (optional): a clickable prototype with presenter helpers and a usability test script
8. **Wrap up**: what AI produced, what humans decided, and which assumptions to validate with real customers

---

## Sub-skills by Group

| Group | Count | Sub-skills |
|---|---|---|
| **Discovery and customer research** | 15 | [`discovery-process`](skills/discovery-process/SKILL.md), [`discovery-interview-prep`](skills/discovery-interview-prep/SKILL.md), [`opportunity-solution-tree`](skills/opportunity-solution-tree/SKILL.md), [`jobs-to-be-done`](skills/jobs-to-be-done/SKILL.md), [`proto-persona`](skills/proto-persona/SKILL.md), [`customer-journey-map`](skills/customer-journey-map/SKILL.md), [`customer-journey-mapping-workshop`](skills/customer-journey-mapping-workshop/SKILL.md), [`voice-of-customer-miner`](skills/voice-of-customer-miner/SKILL.md), [`problem-framing-canvas`](skills/problem-framing-canvas/SKILL.md), [`problem-statement`](skills/problem-statement/SKILL.md), [`lean-ux-canvas`](skills/lean-ux-canvas/SKILL.md), [`storyboard`](skills/storyboard/SKILL.md), [`pol-probe`](skills/pol-probe/SKILL.md), [`pol-probe-advisor`](skills/pol-probe-advisor/SKILL.md), [`derisk-measurement-advisor`](skills/derisk-measurement-advisor/SKILL.md) |
| **Strategy and positioning** | 12 | [`product-strategy-session`](skills/product-strategy-session/SKILL.md), [`positioning-statement`](skills/positioning-statement/SKILL.md), [`positioning-workshop`](skills/positioning-workshop/SKILL.md), [`press-release`](skills/press-release/SKILL.md), [`recommendation-canvas`](skills/recommendation-canvas/SKILL.md), [`swot-analysis`](skills/swot-analysis/SKILL.md), [`pestel-analysis`](skills/pestel-analysis/SKILL.md), [`pestel-delta-monitor`](skills/pestel-delta-monitor/SKILL.md), [`porters-five-forces`](skills/porters-five-forces/SKILL.md), [`ansoff-matrix`](skills/ansoff-matrix/SKILL.md), [`tam-sam-som-calculator`](skills/tam-sam-som-calculator/SKILL.md), [`business-health-diagnostic`](skills/business-health-diagnostic/SKILL.md) |
| **Market and competitive intelligence** | 10 | [`market-landscape-scan`](skills/market-landscape-scan/SKILL.md), [`competitive-analysis-process`](skills/competitive-analysis-process/SKILL.md), [`competitive-intel-watch`](skills/competitive-intel-watch/SKILL.md), [`competitive-research-snapshot`](skills/competitive-research-snapshot/SKILL.md), [`company-intel`](skills/company-intel/SKILL.md), [`company-research`](skills/company-research/SKILL.md), [`battle-card-builder`](skills/battle-card-builder/SKILL.md), [`intel-discipline-advisor`](skills/intel-discipline-advisor/SKILL.md), [`intelligence-collection-disciplines`](skills/intelligence-collection-disciplines/SKILL.md), [`autonomous-investigation`](skills/autonomous-investigation/SKILL.md) |
| **Delivery: PRDs, epics and user stories** | 7 | [`prd-development`](skills/prd-development/SKILL.md), [`epic-hypothesis`](skills/epic-hypothesis/SKILL.md), [`epic-breakdown-advisor`](skills/epic-breakdown-advisor/SKILL.md), [`user-story`](skills/user-story/SKILL.md), [`user-story-splitting`](skills/user-story-splitting/SKILL.md), [`user-story-mapping`](skills/user-story-mapping/SKILL.md), [`user-story-mapping-workshop`](skills/user-story-mapping-workshop/SKILL.md) |
| **Design: pages and app screens** | 2 | [`ui-design`](claude-umbrella/extras/skills/ui-design/GUIDE.md) **(new)**, [`interactive-prototype`](claude-umbrella/extras/skills/interactive-prototype/GUIDE.md) **(new)** |
| **Prioritization and roadmapping** | 4 | [`prioritization-advisor`](skills/prioritization-advisor/SKILL.md), [`roadmap-planning`](skills/roadmap-planning/SKILL.md), [`feature-investment-advisor`](skills/feature-investment-advisor/SKILL.md), [`incoming-request-advisor`](skills/incoming-request-advisor/SKILL.md) |
| **Metrics, pricing and growth** | 7 | [`saas-revenue-growth-metrics`](skills/saas-revenue-growth-metrics/SKILL.md), [`saas-economics-efficiency-metrics`](skills/saas-economics-efficiency-metrics/SKILL.md), [`finance-metrics-quickref`](skills/finance-metrics-quickref/SKILL.md), [`finance-based-pricing-advisor`](skills/finance-based-pricing-advisor/SKILL.md), [`pricing-packaging-tracker`](skills/pricing-packaging-tracker/SKILL.md), [`acquisition-channel-advisor`](skills/acquisition-channel-advisor/SKILL.md), [`organic-growth-advisor`](skills/organic-growth-advisor/SKILL.md) |
| **Stakeholders and facilitation** | 4 | [`stakeholder-identification`](skills/stakeholder-identification/SKILL.md), [`stakeholder-mapping`](skills/stakeholder-mapping/SKILL.md), [`stakeholder-engagement-advisor`](skills/stakeholder-engagement-advisor/SKILL.md), [`workshop-facilitation`](skills/workshop-facilitation/SKILL.md) |
| **AI product work** | 3 | [`ai-shaped-readiness-advisor`](skills/ai-shaped-readiness-advisor/SKILL.md), [`agent-orchestration-advisor`](skills/agent-orchestration-advisor/SKILL.md), [`context-engineering-advisor`](skills/context-engineering-advisor/SKILL.md) |
| **Product lifecycle and end of life** | 8 | [`product-lifecycle-plays`](skills/product-lifecycle-plays/SKILL.md), [`lifecycle-play-advisor`](skills/lifecycle-play-advisor/SKILL.md), [`eol-process`](skills/eol-process/SKILL.md), [`eol-readiness-advisor`](skills/eol-readiness-advisor/SKILL.md), [`eol-checklist`](skills/eol-checklist/SKILL.md), [`eol-message`](skills/eol-message/SKILL.md), [`eol-internal-enablement`](skills/eol-internal-enablement/SKILL.md), [`eol-stakeholder-sequence`](skills/eol-stakeholder-sequence/SKILL.md) |
| **PM career and leadership** | 5 | [`altitude-horizon-framework`](skills/altitude-horizon-framework/SKILL.md), [`director-readiness-advisor`](skills/director-readiness-advisor/SKILL.md), [`vp-cpo-readiness-advisor`](skills/vp-cpo-readiness-advisor/SKILL.md), [`executive-onboarding-playbook`](skills/executive-onboarding-playbook/SKILL.md), [`product-sense-interview-answer`](skills/product-sense-interview-answer/SKILL.md) |
| **Authoring new PM skills** | 2 | [`pm-skill-creator`](skills/pm-skill-creator/SKILL.md), [`skill-authoring-workflow`](skills/skill-authoring-workflow/SKILL.md) |

---

## What This Fork Adds

| Addition | Type | What it does |
|---|---|---|
| [`ui-design`](claude-umbrella/extras/skills/ui-design/GUIDE.md) | Sub-skill | Turns an idea, PRD or user stories into designed pages and app screens: design brief, screen inventory traced to stories, key flows, per-screen specs with empty, loading and error states, visual direction (including Bangla-ready fonts), and a mockup on Claude's Design canvas or in HTML |
| [`interactive-prototype`](claude-umbrella/extras/skills/interactive-prototype/GUIDE.md) | Sub-skill | Turns designs or stories into a clickable, self-contained HTML prototype with working navigation, forms and realistic sample data, presenter helpers (Restart, Show hotspots), and a usability test script |
| [`/design-ui`](claude-umbrella/extras/workflows/design-ui.md) | Workflow | Designs pages or app screens grounded in persona, positioning and stories |
| [`/prototype`](claude-umbrella/extras/workflows/prototype.md) | Workflow | Builds the interactive prototype and test script, designing first if needed |
| [`/idea-to-product`](claude-umbrella/extras/workflows/idea-to-product.md) | Workflow | The end-to-end journey above, with market analysis built into the PRD |
| [Umbrella packaging](claude-umbrella/README.md) | Build | One installable Claude skill under Claude's 200-file limit, rebuilt from the source folders by `claude-umbrella/build.py` |

---

## Get Started in Claude

1. Download [`product-manager-skills.skill`](claude-umbrella/dist/product-manager-skills.skill).
2. In Claude, open **Settings > Capabilities > Skills** and upload the file.
3. If you installed individual skills from this library before, remove them so each framework exists once.
4. In a new chat, try:

```text
/idea-to-product A food delivery app for office workers in Dhaka
```

To rebuild the package after changing a sub-skill or pulling upstream updates: `pip install pyyaml && python3 claude-umbrella/build.py`

---

# About the Original Library

The sections below come from Dean Peters' original README and describe the upstream library, its individual skills and its other install options (Claude Code plugin, Codex, Streamlit). Links to releases point to the upstream repository.

## Why This Exists

Generic AI output is a PM's worst enemy. When you tell your agent "write a PRD" without shared context, you get a generic document that no stakeholder trusts and no engineer can act on.

This library gives both you and your AI agent the same professional foundation: the *why* behind each framework, the failure modes to avoid, and the judgment to apply them correctly. You stop repeating yourself. Your agent stops guessing. The work gets better.

**The goal is dual — functional and pedagogic in equal measure.** Skills equip agents to do PM work at a professional level, and they teach the human PM the reasoning behind each framework — so you can explain it, adapt it, and pass it on. Neither is a byproduct of the other.

---

## What You Can Get Done

Navigate by what you're actually trying to accomplish:

**Framing and strategy**
- [problem-framing-canvas](skills/problem-framing-canvas/SKILL.md) — MITRE's Look Inward / Look Outward / Reframe sequence; stops teams from solving the wrong problem
- [positioning-statement](skills/positioning-statement/SKILL.md) — Geoffrey Moore's template for defining who you serve, what you solve, and how you're different
- [product-strategy-session](skills/product-strategy-session/SKILL.md) — full strategy arc: positioning → problem framing → solution exploration → roadmap (2-4 weeks)

**Stakeholder alignment**
- [stakeholder-identification](skills/stakeholder-identification/SKILL.md) — map every stakeholder before engaging anyone: broad brainstorm → allies/audiences/influencers → R/P/D marking → equity lens → narrow to priority targets
- [stakeholder-mapping](skills/stakeholder-mapping/SKILL.md) — run two complementary grids (Power × Interest for engagement strategy; Impact × Power for whose voice to elevate) and compare to find the gaps
- [stakeholder-engagement-advisor](skills/stakeholder-engagement-advisor/SKILL.md) — per-stakeholder engagement planning: diagnoses their profile and context, then delivers tailored message framing, medium, cadence, and a named next action

**Customer discovery and research**
- [discovery-interview-prep](skills/discovery-interview-prep/SKILL.md) — plans Mom Test-style interviews based on your research goals
- [opportunity-solution-tree](skills/opportunity-solution-tree/SKILL.md) — generates opportunities and solutions, then recommends the best proof-of-concept to test first
- [discovery-process](skills/discovery-process/SKILL.md) — complete discovery cycle: frame → research → synthesize → validate (3-4 weeks)

**Prioritization and roadmapping**
- [prioritization-advisor](skills/prioritization-advisor/SKILL.md) — asks 3-5 questions about your context, then recommends RICE, ICE, Kano, or the right alternative
- [epic-breakdown-advisor](skills/epic-breakdown-advisor/SKILL.md) — splits large epics using Richard Lawrence's 9 patterns
- [roadmap-planning](skills/roadmap-planning/SKILL.md) — gather inputs → define epics → prioritize → sequence → communicate (1-2 weeks)

**Writing PM deliverables**
- [user-story](skills/user-story/SKILL.md) — Mike Cohn format + Gherkin acceptance criteria, with anti-patterns
- [prd-development](skills/prd-development/SKILL.md) — structured PRD: problem → personas → solution → metrics → stories (2-4 days)
- [press-release](skills/press-release/SKILL.md) — Amazon Working Backwards: clarify product vision before writing a line of spec

**Validation and experimentation**
- [pol-probe-advisor](skills/pol-probe-advisor/SKILL.md) — recommends which prototype type to run based on your hypothesis and risk level
- [pol-probe](skills/pol-probe/SKILL.md) — template for documenting lightweight validation experiments before building

**Finance and growth**
- [business-health-diagnostic](skills/business-health-diagnostic/SKILL.md) — diagnoses SaaS health across growth, retention, efficiency, and capital using your real metrics
- [organic-growth-advisor](skills/organic-growth-advisor/SKILL.md) — McKinsey Growth Pyramid triage: diagnoses whether your constraint is in new segments, geographies, channels, or products
- [feature-investment-advisor](skills/feature-investment-advisor/SKILL.md) — build / don't build recommendation using revenue impact, cost, ROI, and strategic value

**Market and competitive intelligence**
- [intel-discipline-advisor](skills/intel-discipline-advisor/SKILL.md) — start here: triages the question on your desk into the right intelligence disciplines, cadence, and executing skill
- [competitive-analysis-process](skills/competitive-analysis-process/SKILL.md) — the six-step umbrella: landscape → product comparison → customer needs → business baseline → positioning → strategic direction
- The investigation chain: [market-landscape-scan](skills/market-landscape-scan/SKILL.md) → [competitive-research-snapshot](skills/competitive-research-snapshot/SKILL.md) → [competitive-intel-watch](skills/competitive-intel-watch/SKILL.md) → [battle-card-builder](skills/battle-card-builder/SKILL.md) — each consumes the prior's schema, so research becomes a cadence instead of a one-off deck
- [tam-sam-som-calculator](skills/tam-sam-som-calculator/SKILL.md) — market sizing three ways: your own numbers, guided interview, or autonomous bottom-up research a skeptical CFO can attack one assumption at a time

**Aging products: extend, replace, or retire**
- [lifecycle-play-advisor](skills/lifecycle-play-advisor/SKILL.md) — start here when a product stops growing: seven transition questions establish the stage, then it picks the play — extend, replace, or retire — and tells you when the honest answer is "nothing yet"
- [product-lifecycle-plays](skills/product-lifecycle-plays/SKILL.md) — the framework behind that call: the PLC strategy grid, the seven replacement hazards, and a risk register whose last column asks *what is Plan B?*
- [eol-process](skills/eol-process/SKILL.md) — the whole sunset in six phases, decide → align → plan → prepare → announce → close, including the post-EOL review everyone skips
- The EOL chain: [eol-readiness-advisor](skills/eol-readiness-advisor/SKILL.md) → [eol-stakeholder-sequence](skills/eol-stakeholder-sequence/SKILL.md) → [eol-checklist](skills/eol-checklist/SKILL.md) → [eol-internal-enablement](skills/eol-internal-enablement/SKILL.md) → [eol-message](skills/eol-message/SKILL.md) — every one runs standalone, sized Light/Standard/Heavy by you

**Career and leadership transitions**
- [director-readiness-advisor](skills/director-readiness-advisor/SKILL.md) — coaches PMs through the PM→Director shift across four situations: preparing, interviewing, newly landed, recalibrating
- [vp-cpo-readiness-advisor](skills/vp-cpo-readiness-advisor/SKILL.md) — coaches Directors through VP/CPO transition, including a CEO interview framework for evaluating roles before you accept
- [executive-onboarding-playbook](skills/executive-onboarding-playbook/SKILL.md) — 30-60-90 day diagnostic playbook for VP/CPO transitions

**AI product work**
- [ai-shaped-readiness-advisor](skills/ai-shaped-readiness-advisor/SKILL.md) — assesses whether you're automating tasks (AI-first) or redesigning how you work (AI-shaped), then tells you which competency to build first
- [context-engineering-advisor](skills/context-engineering-advisor/SKILL.md) — diagnoses context stuffing vs. context engineering and guides memory architecture for AI-powered products
- [agent-orchestration-advisor](skills/agent-orchestration-advisor/SKILL.md) — guides multi-agent workflow design across four dimensions

---

## Get Started

Choose your setup:

| I use... | Get this | Notes |
|---|---|---|
| Claude Desktop or Claude Web | [`pm-skills-starter-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/pm-skills-starter-pack.zip) | Unzip, then upload the individual skill ZIPs to Claude Skills |
| Claude Code | Plugin marketplace | `/plugin marketplace add deanpeters/Product-Manager-Skills`, then `/plugin install product-manager-skills@pm-skills` for everything (or install skills one at a time) |
| Codex | [`pm-skills-codex.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/pm-skills-codex.zip) | Installs `.agents/skills` and `AGENTS.md` |
| Not sure | [`pm-skills-starter-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/pm-skills-starter-pack.zip) | Start here |

**All downloads:** [GitHub Releases](https://github.com/deanpeters/Product-Manager-Skills/releases/latest)

### Start here by situation

Don't know where to begin? Find the line that sounds like your week. Each route is **a suggested order, not a pipeline** — every skill runs on its own, so skip ahead, reorder, or stop after one. The first prompt is real: paste it, swap in your details, and go.

| If this is you... | Try, in this order | Time | Paste this first |
|---|---|---|---|
| **"I have an idea and I don't know if it's real."** | [problem-framing-canvas](skills/problem-framing-canvas/SKILL.md) → [discovery-interview-prep](skills/discovery-interview-prep/SKILL.md) → [pol-probe-advisor](skills/pol-probe-advisor/SKILL.md) | ~1–1.5 hr | `Frame this problem: field sales reps 'don't use the CRM' and leadership wants gamification.` |
| **"A request or mandate just landed on my desk."** | [incoming-request-advisor](skills/incoming-request-advisor/SKILL.md) → [stakeholder-mapping](skills/stakeholder-mapping/SKILL.md) → [prioritization-advisor](skills/prioritization-advisor/SKILL.md) | ~1 hr | `My VP DM'd me: "Any chance the dashboard redesign lands next sprint? Board's asking." Analyze this before I reply.` |
| **"I need to understand the market, fast."** | [market-landscape-scan](skills/market-landscape-scan/SKILL.md) → [competitive-research-snapshot](skills/competitive-research-snapshot/SKILL.md) → [swot-analysis](skills/swot-analysis/SKILL.md) | ~1–2 hr | `Run a market landscape scan on [your market], and tell me the decision it should support.` |
| **"We keep getting compared and losing."** | [positioning-workshop](skills/positioning-workshop/SKILL.md) → [roadmap-planning](skills/roadmap-planning/SKILL.md) *(going bigger: [product-strategy-session](skills/product-strategy-session/SKILL.md), a 2–4 week workflow)* | ~2–3 hr | `Run a positioning workshop for our API monitoring tool — we keep getting compared to Datadog and losing.` |
| **"Time to write it down."** | [prd-development](skills/prd-development/SKILL.md) → [epic-breakdown-advisor](skills/epic-breakdown-advisor/SKILL.md) → [user-story](skills/user-story/SKILL.md) | ~1.5–3 hr | `Build a PRD for self-serve workspace provisioning — here are my discovery notes and the OKR it ladders to.` |
| **"Our product is getting old."** | [lifecycle-play-advisor](skills/lifecycle-play-advisor/SKILL.md) → [eol-readiness-advisor](skills/eol-readiness-advisor/SKILL.md) → [eol-process](skills/eol-process/SKILL.md) | ~30–50 min to a decision | `Help me decide what to do with [product]. Here's what makes me think it's fading: [signals].` |
| **"I'm stepping up a level."** | [director-readiness-advisor](skills/director-readiness-advisor/SKILL.md) *or* [vp-cpo-readiness-advisor](skills/vp-cpo-readiness-advisor/SKILL.md) — pick by where you're headed | ~10–20 min | `I'm 60 days into a Director role and my old peers now report to me — it's awkward and I'm still doing PM work. Coach me.` |
| **"I'm new here, or not sure."** | The [Starter pack](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/pm-skills-starter-pack.zip) — six skills across the craft | — | Install it, then ask: `Which of these skills fits what's on my desk this week?` |

**Why these orders (so you can break them on purpose):**

- **Idea → problem → people → probe.** Name the problem before you ask anyone about it, and ask people before you build anything. The probe comes last because it's the most expensive of the three.
- **Request → decode → map → decide.** Understand what's really being asked before replying, know who else is in the room, *then* ask where it fits. Prioritizing first is how a loud VP becomes your roadmap.
- **Market → competitors → SWOT.** Evidence first, framework last. SWOT on top of no research is opinion with a 2×2 around it.
- **Positioning → roadmap.** Decide who you're for and why you win before choosing what to build. The strategy session is the full-length version when the question is bigger than a quarter.
- **PRD → epics → stories.** The *why* first, then slices, then the smallest writeable pieces. Writing stories first is how a backlog loses its reason.
- **Aging → play → readiness → process.** The first skill may say **"nothing yet"** — extending or harvesting is a legitimate answer, and starting here does not commit you to a sunset.

**On Claude Desktop or Web?** Several of these skills aren't in a themed pack. Grab them one at a time from the [download shelf](dist/), or take the All-skills pack.

### Themed packs for Claude Desktop / Web

Each pack below is a ZIP of upload-ready skill ZIPs — unzip, then upload individuals to Claude Skills:

| Pack | Download | What's inside |
|---|---|---|
| Starter | [`pm-skills-starter-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/pm-skills-starter-pack.zip) | Core skills across all categories |
| Discovery | [`02-discovery-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/02-discovery-pack.zip) | Research, interviewing, synthesis |
| Strategy | [`03-strategy-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/03-strategy-pack.zip) | Positioning, roadmapping, prioritization |
| Delivery | [`04-delivery-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/04-delivery-pack.zip) | PRDs, stories, epics |
| AI PM | [`05-ai-pm-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/05-ai-pm-pack.zip) | Context engineering, orchestration, readiness |
| Market Intel | [`06-market-intel-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/06-market-intel-pack.zip) | The full Market Intelligence Suite: disciplines, investigation chain, frameworks, monitors |
| Lifecycle & EOL | [`07-lifecycle-eol-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/07-lifecycle-eol-pack.zip) | Aging products: extend, replace, or retire — plus the full sunset process |
| All skills | [`99-all-skills-pack.zip`](https://github.com/deanpeters/Product-Manager-Skills/releases/latest/download/99-all-skills-pack.zip) | All 77 skills |

### Install guides

- [Claude Desktop / Web](docs/INSTALL-CLAUDE-DESKTOP.md)
- [Claude Code](docs/INSTALL-CLAUDE-CODE.md)
- [Codex](docs/INSTALL-CODEX.md)
- [Platform chooser for non-technical PMs](docs/PM%20Skills%20Rule-of-Thumb%20Guide.md)

---

## Try It First — Streamlit (beta)

Not ready to wire skills into your agent setup? Run the local playground first and kick the tires in your browser.

```bash
pip install -r app/requirements.txt
streamlit run app/main.py
```

What you can do:
- **Learn** — browse setup and integration paths without leaving the app
- **Find My Skill** — describe your situation in plain English and get recommended skills
- **Run Skills** — run a skill with your own scenario once you know what you want

Multi-provider support: Anthropic, OpenAI, Ollama. API keys via environment variables only (no in-app key entry).

Docs: [`app/STREAMLIT_INTERFACE.md`](app/STREAMLIT_INTERFACE.md) · [`app/.env.example`](app/.env.example)

Feedback welcome via [GitHub Issues](https://github.com/deanpeters/Product-Manager-Skills/issues) or [LinkedIn](https://linkedin.com/in/deanpeters).

---

## 70 Skills, 3 Types

Skills are organized in three tiers that build on each other:

```
┌────────────────────────────────────────────────────────┐
│  WORKFLOW SKILLS (19)                                  │
│  Complete end-to-end PM processes (days to weeks)      │
│  Example: run a full discovery cycle or write a PRD    │
└────────────────────────────────────────────────────────┘
                       ↓ orchestrates
┌────────────────────────────────────────────────────────┐
│  INTERACTIVE SKILLS (27)                               │
│  Guided discovery — 3-5 questions, then recommendations│
│  Example: "Which prioritization framework fits here?"  │
└────────────────────────────────────────────────────────┘
                       ↓ uses
┌────────────────────────────────────────────────────────┐
│  COMPONENT SKILLS (24)                                 │
│  Templates for specific PM deliverables (30-90 min)    │
│  Example: write a user story with acceptance criteria  │
└────────────────────────────────────────────────────────┘
```

**Interactive skills use an Adaptive Decision Ladder.** Instead of dumping a framework at you, an interactive skill asks 3-5 targeted questions about your specific context, then offers numbered recommendations — each with a clear "use this when" rationale. You pick a path. The skill executes it and explains the *why* as it goes. If you want to just learn the framework without doing the work, you can ask that too — the skill coaches you either way. This is ABC — Always Be Coaching — in practice.

**Full catalog:** [catalog/INDEX.md](catalog/README.md) — all 77 skills with descriptions, or browse `skills/` directly.

---

## How a Skill File Works

Every `SKILL.md` follows the same structure:

| Section | What it contains |
|---|---|
| **Frontmatter** | `name`, `description`, `type`, `intent`, `best_for`, `scenarios` |
| **Purpose** | What this skill does and when to reach for it |
| **Input** | What you *can* bring (with example invocations) — inline input is used, not re-asked, and arriving empty-handed is fine: the skill walks you through it |
| **Key Concepts** | Frameworks, definitions, anti-patterns — with vocabulary explained |
| **Application** | Step-by-step instructions an agent (or human) can follow |
| **Examples** | Real-world cases showing both good and bad versions |
| **Common Pitfalls** | Named failure modes with consequences and corrections |
| **References** | Related skills and external frameworks |

The `best_for` frontmatter field lists 3-5 specific scenarios where the skill is most useful — helpful for quickly scanning whether a skill fits your situation.

**Why no `$ARGUMENTS` templating?** Other skill libraries use Claude Code's `$ARGUMENTS` substitution for input. We deliberately don't: it only expands in Claude Code (it renders as literal syntax in Claude Desktop/Web, Codex, and the Streamlit playground), and it teaches the human reader nothing. Instead, every skill has a plain-language `## Input` section that works on every runtime — and makes clear you can show up with full context, partial context, or nothing at all and be guided through the rest. Full rationale in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Works With

Claude Code · Claude Desktop · Claude Web · OpenAI Codex · ChatGPT · Cursor · Windsurf · n8n · LangFlow · CrewAI · Gemini · any agent that reads structured markdown

See [docs/Platform Guides for PMs.md](docs/Platform%20Guides%20for%20PMs.md) for platform-specific setup.

---

## Docs

| Document | Purpose |
|---|---|
| [Using PM Skills 101](docs/Using%20PM%20Skills%20101.md) | Beginner-friendly orientation — setup without technical overload |
| [Platform Guides for PMs](docs/Platform%20Guides%20for%20PMs.md) | Tool-by-tool setup chooser for every supported platform |
| [Using PM Skills with Claude](docs/Using%20PM%20Skills%20with%20Claude.md) | Claude Code + GitHub ZIP upload for Claude Desktop/Web |
| [Using PM Skills with Codex](docs/Using%20PM%20Skills%20with%20Codex.md) | Local workspace + GitHub-connected Codex on ChatGPT |
| [Using PM Skills with ChatGPT](docs/Using%20PM%20Skills%20with%20ChatGPT.md) | GitHub app, Custom GPT Knowledge, and Project-based usage |
| [Using PM Skills with Slash Commands 101](docs/Using%20PM%20Skills%20with%20Slash%20Commands%20101.md) | Turn skills into reusable slash commands like `/pm-story` |
| [Add-a-Skill Utility Guide](docs/Add-a-Skill%20Utility%20Guide.md) | End-to-end guide for generating and validating new skills |
| [Market Intelligence Suite Summary](docs/Market%20Intelligence%20Suite%20Summary.md) | The 14-skill competitive/market research suite: disciplines, chain, and which skill to run when |
| [Lifecycle & EOL Suite Summary](docs/Lifecycle%20and%20EOL%20Suite%20Summary.md) | The 8-skill lifecycle/sunset suite: the three plays, the EOL chain, and right-sizing |
| [Building PM Skills](docs/Building%20PM%20Skills.md) | How raw PM content gets distilled into agent-ready skills |
| [START_HERE.md](START_HERE.md) | 60-second onboarding for local repo users |

---

## What's New

**v0.84 — August 10, 2026 · The Lifecycle & End-of-Life Suite**
- **7 new skills + 1 upgrade** for the part of product management nobody trains you on: what to do with a product that has stopped growing, and how to retire one without losing the customer
- Start upstream of the kill decision. [`lifecycle-play-advisor`](skills/lifecycle-play-advisor/SKILL.md) and [`product-lifecycle-plays`](skills/product-lifecycle-plays/SKILL.md) diagnose where a product actually sits using seven transition questions, then pick between the three plays — **extend, replace, or retire**. Includes the seven replacement hazards and a risk register whose contingency column asks the question everyone skips: *what is Plan B?*
- The EOL chain: [`eol-readiness-advisor`](skills/eol-readiness-advisor/SKILL.md) (go/no-go, and it will tell you to hold) → [`eol-stakeholder-sequence`](skills/eol-stakeholder-sequence/SKILL.md) (Legal before Finance before Sales — get the order wrong and you find the landmines after the announcement) → [`eol-checklist`](skills/eol-checklist/SKILL.md) (phase-gated, an owner on every item) → [`eol-internal-enablement`](skills/eol-internal-enablement/SKILL.md) (your teams ready *before* customers hear) → [`eol-message`](skills/eol-message/SKILL.md) (upgraded: three transition paths including the honest no-replacement case) → [`eol-process`](skills/eol-process/SKILL.md) (the whole thing, six phases, including the post-EOL review everybody skips)
- **Right-sizing is a dial you set, not a verdict handed to you.** Every skill offers Light / Standard / Heavy, defaults to Standard, and names what a lighter choice leaves uncovered. A feature deprecation should never get a flagship playbook — that's how teams learn to ignore EOL process on the sunset that actually matters
- **No tight coupling.** Every skill runs standalone; the workflow is a recommended route through independent stops, not a pipeline. Enter wherever you actually are — including mid-sunset, with a diagnostic that maps symptoms ("Support is drowning") to the phase that got skipped
- Library now at **77 skills** · full story in the [release note](docs/announcements/2026-08-10-v0-84-lifecycle-and-eol-suite.md)

**v0.83 — July 17, 2026 · The Market Intelligence Suite**
- **14 new skills + 2 major upgrades** — the biggest single addition in the library's history. Run competitive and market research like an intelligence agency instead of a term paper: eight collection disciplines (OSINT → MASINT), signal → inference chains, confidence stacking, and a fusion cadence
- New interaction mode: [`autonomous-investigation`](skills/autonomous-investigation/SKILL.md) — the protocol for research that proceeds *without* you. Question budgets, a search-plan gate, **Fact / Inference / Assumption** labels on every claim, do-not-invent lists, and stable diffable schemas, so investigations can run on a schedule and you can diff this quarter against last
- The investigation chain ([market-landscape-scan](skills/market-landscape-scan/SKILL.md) → [competitive-research-snapshot](skills/competitive-research-snapshot/SKILL.md) → [competitive-intel-watch](skills/competitive-intel-watch/SKILL.md) → [battle-card-builder](skills/battle-card-builder/SKILL.md)), evidence-cited strategy frameworks ([swot-analysis](skills/swot-analysis/SKILL.md), [porters-five-forces](skills/porters-five-forces/SKILL.md), [ansoff-matrix](skills/ansoff-matrix/SKILL.md)), monitors and miners ([voice-of-customer-miner](skills/voice-of-customer-miner/SKILL.md), [pricing-packaging-tracker](skills/pricing-packaging-tracker/SKILL.md), [pestel-delta-monitor](skills/pestel-delta-monitor/SKILL.md)), and the six-step umbrella [competitive-analysis-process](skills/competitive-analysis-process/SKILL.md)
- Upgraded: `tam-sam-som-calculator` (three entry modes, including autonomous bottom-up research) and `company-intel` (Executive Signal Refresh rerun pattern — Then/Now diffs and **Dropped Language**: what leaders *stop* saying is often the strongest signal)
- Library now at **70 skills** · full story in the [release note](docs/announcements/2026-07-17-v0-83-market-intelligence-suite.md)

**v0.82 — July 8, 2026**
- Added `incoming-request-advisor` (Interactive) — drop in a Slack ping, email, mandate, or escalation and get a structured breakdown that separates the literal ask from the real job-to-be-done, reads sender power and stake, and points you toward a reply. Ships with a copy/paste template so you can run it by hand too
- **New: a browsable [download shelf](dist/) at `/dist`** — no terminal, no Releases tab. Read the plain-language [README](dist/README.md), scan the [CATALOG](dist/CATALOG.md), and download any skill or pack straight from the repo. Built for PMs who just want the skills
- Library now at **56 skills**

**v0.81 — July 4, 2026**
- Every skill now has a required `## Input` section: what to bring, what happens to context you supply up front (it's used, not re-asked), and reassurance that arriving empty-handed is fine — the guided flow covers the rest
- Added `argument-hint` autocomplete for Claude Code users; deliberately **no** `$ARGUMENTS` templating — it breaks on every other runtime and teaches the reader nothing ([why](CONTRIBUTING.md))
- Validator now enforces the convention: skills fail without an Input section or with bare `$ARGUMENTS` in the body
- Streamlit playground shows each skill's "What to bring (all optional)" before you start a session
- Restored `agent-orchestration-advisor` (Interactive) — the multi-agent workflow design skill was referenced everywhere but only existed on an orphaned commit; recovered from git history and brought up to current standards

**v0.80 — June 19, 2026**
- Added `stakeholder-identification` (Component) — comprehensive stakeholder brainstorm using allies/audiences/influencers, R/P/D marking, equity lens, and bias check; narrows to priority targets
- Added `stakeholder-mapping` (Component) — two complementary grids (Power × Interest + Impact × Power); comparing outputs reveals who you're under-engaging relative to how much the product affects them
- Added `stakeholder-engagement-advisor` (Interactive) — per-stakeholder engagement planning via Adaptive Decision Ladder: three questions on profile, power/impact, and context deliver tailored message framing, medium, cadence, and a named next action

All three adapted from the [MITRE Innovation Toolkit](https://itk.mitre.org) via the companion repo [MITRE ITK Skills](https://github.com/deanpeters/MITRE-ITK-Skills) — worth a bookmark if you work in discovery, facilitation, or cross-functional product strategy.

**v0.79 — May 15, 2026**
- Added `organic-growth-advisor` — McKinsey Growth Pyramid triage for new segments, geographies, channels, or products
- Added `pm-skill-creator` — interactive skill for designing repo-compliant skills via guided conversation
- Fixed missing `.claude-plugin/plugin.json` that silently blocked Claude Code skill discovery
- Added configurable input length guard (`PM_MAX_INPUT`) and path traversal protection to helper scripts

→ [Full changelog](docs/CHANGELOG.md)

---

## Contributing

Found a gap? Have a PM framework worth formalizing? The bar is pedagogic — skills must teach the *why*, not just the *how*.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, or open an issue to start a conversation.

---

## License

[CC BY-NC-SA 4.0](LICENSE) — non-commercial use with share-alike.

**Everything in this repository — every skill, template, and doc — is licensed CC BY-NC-SA 4.0. There is no mix of licenses here.**

Some skills note in their Provenance sections that they were adapted from [product-manager-prompts](https://github.com/deanpeters/product-manager-prompts), Dean's earlier prompt library. That repo has the same author, so there is no license conflict: a license grants permissions to *other* people, and a copyright holder is free to adapt and relicense their own work. Those Provenance lines are lineage — a breadcrumb back to where an idea started — not a license dependency. No third-party MIT-licensed text is incorporated anywhere in this library.

**In plain terms:**

- ✅ **Use these skills in your day job** — at a for-profit company, with your team, in your agents. That's what they're for.
- ✅ **Adapt and remix them** — share what you build under this same license, with credit.
- ✅ **Teach with them** — workshops, brown bags, mentoring, sending the ladder down.
- ❌ **Don't sell them** — no repackaging the skills themselves into a paid product, course, or service without expressed written permission.
- 🤔 **Not sure your use qualifies?** [Open an issue](https://github.com/deanpeters/Product-Manager-Skills/issues) and ask. If you're using these in the spirit they were built — to get better at the craft and help others do the same — the answer is almost certainly yes.

The companion prompt library, [product-manager-prompts](https://github.com/deanpeters/product-manager-prompts), carries the same CC BY-NC-SA 4.0 license as of its v2.3.0, with its own plain-language permissions (stricter on commercial use) — see its [LICENSING.md](https://github.com/deanpeters/product-manager-prompts/blob/main/LICENSING.md), which governs that repo.

---

## Questions

- **GitHub Issues:** [Report bugs or suggest features](https://github.com/deanpeters/Product-Manager-Skills/issues)
- **LinkedIn:** [Dean Peters](https://linkedin.com/in/deanpeters)
- **Productside:** [AI PM consulting and training](https://productside.com)
