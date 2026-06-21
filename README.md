# ABM for Mid-Market & Enterprise

A Claude Agent Skill for designing and pressure-testing account-based marketing (ABM) programs for mid-market and enterprise B2B SaaS.

Created by **Monica Dinu**. Released under the MIT License.

## What this skill does

It walks through a complete ABM program design — from deciding whether ABM even fits, through account selection and tiering, buying-group engagement with signal-triggered plays, sales/marketing alignment, and a revenue/relationships/reputation measurement model. It's built as a strategic operating model, not a checklist.

The skill is grounded in the canonical ABM practitioners:

- **Bev Burgess / ITSMA / Inflexion** — the 3 Rs (Reputation, Relationships, Revenue), strategic ABM, the M2A anti-pattern, pilot→prove→scale
- **Sangram Vajre** — TEAM framework (Target, Engage, Activate, Measure), flip-the-funnel
- **ITSMA / Momentum** — 1:1 / 1:few / 1:many coverage taxonomy
- **FIRE model** — Fit, Intent, Recency, Engagement for account selection
- **Kaylee Edmondson / DemandLoops** — signal-based play library (ABM-fit subset)

Plus a battle-tested inbound-ABM hybrid layer covering customer-research-first framing, the curated-roundtable content flywheel, the high-touch event motion, and leading→lagging measurement.

## The six phases

```
0. INTAKE     → Gather four required inputs (hard gate — won't proceed without them)
1. QUALIFY    → Should this company do ABM at all? (kill-switch)
2. FRAME      → Customer research, 3 Rs goals, sales+marketing alignment
3. SELECT     → Build target account list (FIRE) + elicit trigger signals
4. TIER       → Choose coverage model (strategic / cluster / programmatic)
5. ENGAGE     → Per-tier play stack + signal→play activation + sales/marketing RACI
6. MEASURE    → Leading metrics from day one → lagging metrics for the C-suite
```

## The four required inputs (Phase 0)

The skill won't design a program without these — it asks for what it can't find itself:

1. **ICP definition** — industry, anchor customers, firmographics, geography, vertical focus
2. **Company product and positioning** — what they sell and how it's positioned
3. **ACV and sales-cycle ballpark** — drives the qualify gate and tier sizing
4. **Buying committee and each member's pain** — economic buyer, champion, technical evaluator, blockers

It looks before it asks (searches context, uploaded files, the web) and only asks for genuine gaps.

## What's in the skill

```
abm-enterprise/
├── SKILL.md                              # Main skill (the operating model)
├── references/
│   ├── frameworks.md                     # Strategic map, 3 Rs, flip-the-funnel
│   ├── account-selection.md              # FIRE rubric, signal taxonomy, list sizing
│   ├── coverage-models.md               # Tier design, budget split, M2A, pilot-to-scale
│   ├── engagement-plays.md              # Buying-group mapping, event runbook, roundtable flywheel
│   ├── signal-plays.md                  # ABM-fit signal→play library (from DemandLoops)
│   ├── sales-marketing-alignment.md     # Full RACI, SLAs, joint account review
│   └── measurement.md                   # 3 Rs metric tree, engagement scoring, C-suite template
├── CREDITS.md                            # Framework attributions
├── LICENSE                               # MIT
└── README.md                             # This file
```

## Installation

### Option 1: Install the .skill file

1. Download `abm-enterprise.skill` from the [Releases](../../releases) page
2. In Claude → Settings → Skills, drag and drop the `.skill` file
3. The skill will trigger automatically on relevant prompts

### Option 2: Install from source

1. Clone this repo
2. Copy the `abm-enterprise/` folder into your Claude skills directory
3. The skill will trigger automatically on relevant prompts

## Trigger phrases

The skill activates on prompts like:

- "Build an ABM program for [company]"
- "Should we do ABM?"
- "Target enterprise accounts"
- "Tier our account list"
- "Design a 1:1 / 1:few program"
- "Account-based GTM"
- "How do we land [named logo]"
- "Build a target account list"
- Or any request to win named high-value accounts rather than run volume demand gen

## When NOT to use this skill

- Pure volume/inbound demand gen with no named-account focus
- SMB/PLG self-serve motions where ABM economics don't hold
- When the ACV is too low, the cycle too short, or the buyer is a single person (the skill's Phase 1 will tell you this)

## Credits

See [CREDITS.md](CREDITS.md) for full attribution of the practitioner frameworks this skill synthesizes.

## License

MIT — see [LICENSE](LICENSE).
