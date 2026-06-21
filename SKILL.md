---
name: abm-enterprise
description: Design and pressure-test account-based marketing (ABM) programs for mid-market and enterprise B2B SaaS — qualifying whether ABM fits, account selection and tiering, coverage-model design (strategic / cluster / programmatic), buying-group engagement with explicit sales/marketing alignment, and a revenue/relationships/reputation measurement model. Grounded in the canonical ABM practitioners (Burgess/ITSMA, Vajre, 1:1/1:few/1:many tiering, FIRE). Use whenever someone is building, auditing, or advising on an ABM or account-based GTM motion. Trigger on "build an ABM program", "should we do ABM", "target enterprise accounts", "tier our account list", "design a 1:1 / 1:few program", "ABM for [company]", "account-based GTM", "how do we land [named logo]", "build a target account list", or any request to win named high-value accounts rather than run volume demand gen. Do NOT use for pure volume/inbound demand gen with no named-account focus, or SMB/PLG self-serve motions.
license: MIT
metadata:
  author: Monica Dinu
---

# ABM for Mid-Market & Enterprise

> Created by Monica Dinu. Released under the MIT License.

This skill designs and pressure-tests account-based marketing programs where the unit of work is a **named account**, not a lead — for deals big enough, complex enough, and slow enough that personalized, coordinated effort across marketing, sales, and CS pays for itself.

It synthesizes the canonical ABM practitioners (Bev Burgess / ITSMA / Inflexion; Sangram Vajre; the ITSMA/Momentum coverage taxonomy; the FIRE selection model) with a battle-tested inbound-ABM hybrid playbook. Use it as a strategic operating model, not a checklist. The frameworks are tools; the judgment is in choosing which to apply and being honest about whether ABM fits at all.

## The one thing that matters most

ABM fails when it's run as "marketing to a list" — mass email and display ads pointed at account names, with no sales coordination and no real personalization. Bev Burgess calls this trap **M2A (Marketing to Accounts)**, and it's the single most common way programs die. Real ABM treats each account (or tight cluster) as **a market of one**, with plays coordinated across the whole revenue team. Whenever a program drifts toward volume, name it.

## Decision flow

Work through these phases in order. Stop and surface findings to the user between phases — ABM design is full of judgment calls they'll want to weigh in on (which accounts, how many tiers, how much personalization). Don't silently barrel through to a finished plan.

```
0. INTAKE     → Gather the four required inputs. DO NOT proceed without them. (hard gate)
1. QUALIFY    → Should this company / segment do ABM at all? (kill-switch)
2. FRAME      → ICP, the 3 Rs goals, sales+marketing alignment
3. SELECT     → Build the target account list (FIRE model)
4. TIER       → Choose the coverage model (strategic / cluster / programmatic)
5. ENGAGE     → Buying-group plays per tier (Vajre's TEAM, events, content flywheel)
6. MEASURE    → Revenue / Relationships / Reputation, leading + lagging
```

### Phase 0 — Intake (hard gate, do not skip)

An ABM program built on a guessed product, invented ICP, or assumed deal economics is worse than useless — it looks like real work and sends the company down a wrong, expensive path. Every downstream phase depends on these inputs: Qualify needs ACV and cycle length; Select needs the ICP; Engage needs the buying committee and their pains. So before designing anything, confirm you actually have the four inputs below. If any are missing, **stop and ask for them** — proactively, in a short numbered list — and do not proceed to Phase 1 until they're supplied.

First, try to fill these yourself from context, memory, uploaded files, connected drives, or the web (the company may be one the user has briefed before, or a real company with a public web presence — look before asking). Asking for something the user already gave you is its own kind of failure. But if a genuine gap remains after looking, ask — don't invent, and don't paper over it with a plausible assumption.

**Partial intake is the normal case — handle it gracefully.** Most of the time *some* inputs are already in hand (in a brief, a SoW, the company's website) and some are genuinely missing. Don't bounce the whole request back. Instead: briefly **confirm** what you already have ("I've got the product, positioning, and ACV from your brief — €X, Y-month cycle"), then ask **only** for the genuine gaps, as a short numbered list. This respects the work the user has already done and keeps momentum. A binary "give me all four or I stop" is the wrong behavior when three of the four are sitting in front of you.

The four required inputs:

1. **ICP definition** — industry, example/anchor customers, company firmographics (size, revenue, employee count), geography, and any vertical focus. This is the blueprint everything in Select and Tier is built on.
2. **Company product and positioning** — what they actually sell, and how it's positioned (category, differentiation, the "why us"). Personalization is only as good as the understanding of what's being sold.
3. **ACV and sales-cycle ballpark** — even rough ranges. These drive the Phase 1 qualify gate (do 1:1 economics hold?) and the tier sizing. Without them, Qualify is a guess.
4. **Buying committee** — who's typically in the room (economic buyer, champion, technical evaluator, users, blockers, procurement) **and the pain each one carries.** ABM engages a group; you can't design group plays without knowing the group and what each member is trying to solve.

The one exception to the hard stop: if the user explicitly says an input is unknown because the engagement is brand-new and asks you to proceed on assumptions anyway, you may — but then state each assumption *explicitly and labeled* (e.g. "[ASSUMED]") at the top of the output, and flag that the plan rises or falls on the user confirming them. The default is ask-first; proceeding on labeled assumptions is only on the user's say-so, never your own initiative.

Once all four are in hand (or explicitly waived), proceed to Phase 1.

### Phase 1 — Qualify (the kill-switch)

ABM has real economics. Before designing anything, check whether they hold. If they don't, say so plainly — recommending volume demand gen or a PLG motion instead is the honest answer, and it protects the client from burning budget on 1:1 plays that can't pay back.

Rough thresholds (guidelines, not laws — a strong fit on two can outweigh a weak third):
- **Deal size** large enough to justify personalized effort. Below roughly €15–20K ACV, 1:1 economics rarely work; push toward cluster or programmatic, or skip ABM.
- **Sales cycle** long enough for multi-touch engagement to compound (roughly 30+ days). If deals close in a week, there's no room for a coordinated campaign.
- **Buying committee** of more than ~2 people. ABM's whole premise is engaging a *group*; with a single buyer you want lead-based tactics, not account orchestration.
- **A finite, identifiable set of high-value accounts.** If the TAM is hundreds of thousands of undifferentiated SMBs, ABM's focus advantage disappears.

A textbook *yes* looks like this: a new product that needs market education (you can't cold-call someone to sell a solution to a problem they don't yet know they have), a slowing or saturated market where broad outbound has gotten expensive, a long considered-purchase cycle, and a clearly identifiable set of target accounts you can detect with a specific trigger signal. When those line up, ABM is the right motion.

If the answer is *yes*, proceed. If *no*, explain why and what to do instead.

### Phase 2 — Frame

Three things get set here, in this order.

**Customer research first — always.** A successful program doesn't start with tactics, it starts with listening. Run deep-dive interviews with recent customers and qualified prospects. The most useful positioning questions are simple: *"How did you solve this before?"* and *"What other solutions did you consider?"* Consolidate into a strategic map — a single source of truth that flows from mission/vision down to strategic narrative and aligns the whole company. This step is non-negotiable; ABM personalization is only as good as the customer understanding underneath it.

**Set goals against the 3 Rs (Burgess / ITSMA).** ABM delivers on three fronts, and a program should declare which it's optimizing:
- **Revenue** — pipeline and closed-won from target accounts (new logo *or* expansion).
- **Relationships** — depth and seniority of engagement inside the buying group; executive relationships.
- **Reputation** — how known and credible you are inside the account and its peer set.
Most B2B teams default to revenue-only and then can't explain a long strategic program to the C-suite. The 3 Rs give a growth narrative that survives a slow quarter.

**Lock sales+marketing alignment now, not later.** ABM is one team. Vajre's reframe — "ABM is B2B" — only works when sales co-owns the account list and the plays. The classic failure is marketing building a list in isolation. Make the target account list a *joint* artifact (Phase 3), and set the alignment contract up front: who owns the list, who runs research, who routes signals, who does outreach, who measures what. This is so central to whether ABM works that it gets its own treatment — see the **Critical interactions: who does what** section below, and `references/sales-marketing-alignment.md` for the full RACI, the shared-SLA model, and the joint account-review cadence.

See `references/frameworks.md` for the strategic-map structure and the full 3 Rs measurement tree.

### Phase 3 — Select accounts (FIRE)

Build the target account list with sales as equal partners. The **FIRE** model scores fit and timing:
- **Fit** — firmographic + technographic match to ICP (the blueprint of your best customers).
- **Intent** — third-party / first-party signals the account is researching the problem now.
- **Recency** — how fresh those signals are; recent beats stale.
- **Engagement** — existing footprint (site visits, content, past conversations, warm contacts).

Layer in **industry-specific trigger signals** — this is the edge. Generic intent data is table stakes; the differentiation is in signals unique to the vertical that competitors aren't watching. A classic example: a real-estate-finance tool treated a *new building permit issued* as its buying signal, because it meant a development project was starting and the pain was about to become acute. For a manufacturing/food buyer it might be a new facility, a regulatory filing, a leadership hire, or an expansion announcement. Surface these and feed them into CRM as real-time alerts that tell sales **who to contact and why** — this is where ABM stops being a list and becomes a motion.

**Elicit the signal list explicitly — don't assume it.** Once the ICP is defined, the single most valuable thing you can do is pin down *which* trigger signals this company should watch. Don't guess them silently. Propose a starting menu of **3–4 candidate signals** tailored to the ICP and vertical, and explicitly invite the user to add their own — they know their market's tells better than any generic list. Present it as a short pick-and-add prompt, for example:

> Based on the ICP, here are candidate trigger signals to instrument. Which should we prioritize — and what would you add?
> 1. [Vertical-specific event — e.g. "new core-system modernization announced"]
> 2. [Role-change signal — e.g. "new VP/Head of [function] hired" — opens a 90-day mandate window]
> 3. [Regulatory/market event relevant to the buyer's line of business]
> 4. [First/third-party intent — content consumption, competitor-comparison research]
> — plus any signals specific to your market that I've missed.

Take the signals the user confirms or adds and carry them into the FIRE Intent/Recency scoring and into the Activate hand-off (Phase 5), where each signal maps to an alert and a play. A signal that doesn't reach a rep with context is wasted. See `references/account-selection.md` for the full signal taxonomy by vertical.

Inflexion's 2026 benchmark shows the criteria that actually drive prioritization in practice: **future growth potential** dominates, followed by current revenue, competitive strength, and existing executive engagement. Weight the score toward growth potential, not just current size.

**Keep the list small.** Focus is the whole point. A focused market-entry program might run ~150 target accounts (~800 contacts) — not thousands. "Less is more" is what enables the personalization and multi-channel depth that breaks through.

See `references/account-selection.md` for a scoring rubric, signal taxonomy by vertical, and list-sizing math by tier.

### Phase 4 — Tier (choose the coverage model)

The classic taxonomy still anchors the thinking, but the modern practice (Inflexion 2026) is a **blended model** — strategic ABM as the backbone, with lighter motions extending reach without diluting the top tier. Match personalization and resource to account value:

| Tier | Model | Count (typical) | What each account gets |
|---|---|---|---|
| 1 | **Strategic (1:1)** | a few dozen | Deep per-account research, custom narrative, bespoke content/events, named exec sponsor. The highest-ROI, hardest-to-scale motion. |
| 2 | **Cluster (1:few)** | tens → low hundreds | Semi-custom plays for accounts sharing an industry/persona/use case. Personalized at the *segment* level. |
| 3 | **Programmatic (1:many)** | hundreds → thousands | Tech-driven: dynamic ads, intent-triggered sequences, account-personalized landing pages. Feeds intent up into Tiers 1–2. |

The three tiers aren't a ladder you climb — they're a **portfolio you run at once**. Tier 3 surfaces intent that promotes accounts into Tier 2 and 1; Tier 1 wins become the proof that powers Tier 3 content. Don't run expensive 1:1 plays on low-value accounts (kills ROI), and don't leave whale accounts on programmatic-only (leaves money on the table).

A pragmatic default for a first program: pick **one tier to do excellently** rather than three tiers half-built. Usually that's a tight strategic or cluster pilot you can later scale — Burgess's "land a pilot, prove it, then scale" path.

See `references/coverage-models.md` for how to split budget across tiers, the M2A anti-pattern in detail, and the pilot-to-scale sequence.

### Phase 5 — Engage the buying group

Plays run per tier, but the spine is Vajre's **TEAM** framework:
- **Target** — the right accounts (Phases 3–4) and the right *people* in them: map the full buying committee (economic buyer, champion, users, blockers, procurement), not a single contact.
- **Engage** — reach the group in meaningful, personalized ways. Substance over volume metrics. Multi-channel and coordinated.
- **Activate** — arm sales. ABM has "marketing" in the name but sales activation is the hinge: real-time signal alerts, account briefs, talk tracks, warm intros. When the nurture is on-point, sales does what it does best.
- **Measure** — Phase 6.

**Map the buying group before any play.** For each account, lay out the committee and your coverage of it — economic buyer, champion, technical/security evaluator, users, procurement, and any blocker/incumbent-defender. A deal single-threaded on one champion is fragile; multithread. Each role cares about something different, so the plays below are aimed at *roles*, not just accounts.

**Per-tier tactics menu.** Don't run a single play per tier — run a coordinated *stack*. Pick the ones that fit the company's motion and budget; the point is breadth of coordinated touch, not doing all of them. The two marquee plays (the executive roundtable→content flywheel and the high-touch event motion) are portable across tiers — run them at the cluster level for Tier 2.

**Tier 1 — Strategic (1:1):**
- Per-account research dossier + a narrative built for *that* account's business issues
- Named executive sponsor program (your exec ↔ their exec)
- Bespoke 1:1 events — private dinners, executive briefings at your office or theirs
- Custom microsite / value-hypothesis doc / tailored ROI model
- A seat at a curated executive roundtable (invite their exec)
- Direct mail and executive gifting tied to the account's context
- Warm-intro orchestration via partners, investors, advisors, or mutual connections
- Personalized video from the account owner or an exec

**Tier 2 — Cluster (1:few):**
- Industry/persona-specific content, landing pages, and case studies (one asset serves the whole cluster)
- Cluster roundtables and webinars grouped by shared pain or line of business
- Semi-personalized multi-channel sequences (email + LinkedIn + retargeting), keyed to the cluster's trigger
- Vertical ROI calculators and benchmark reports
- Fringe events / private gatherings at industry conferences the cluster attends
- Co-marketing with a partner credible to that segment

**Tier 3 — Programmatic (1:many):**
- Dynamic display ads (account logo + industry/role messaging)
- Intent-triggered email and LinkedIn sequences fired by signal
- Account-personalized landing pages and microsites at scale
- Competitor-comparison pages for accounts researching alternatives
- Programmatic retargeting that surfaces intent up into Tiers 1–2

### Signal → play activation (turning a tactic into a triggered motion)

The per-tier menus above are *what* you can do; this is *when* and *in what sequence*. The discipline that separates real ABM from a static tactic list: a **play** is how you respond to a specific moment at a specific account — something fires, you act on it with a sequenced, account-specific touch. (Contrast a campaign, which broadcasts a POV to a market on a calendar.) ABM runs on plays, not campaigns.

This connects directly to the trigger signals you elicited in Phase 3: each signal should map to a pre-designed play, so when it fires, sales/marketing already know the sequence. Not every demand-gen play suits ABM, though — the ones that fit are **account-level, buying-group-oriented, and concentrated on Tier 1–2**. Volume and product-led plays (free-trial nudges, single-lead inbound follow-up, T4 catch-all blasts) belong to a different motion; don't smuggle them in.

**The ABM-fit play families** (full set, with triggers and sequences, in `references/signal-plays.md`):

- **Account-signal plays (3rd-party) — the backbone.** Fire on a *named target account*: a relevant new hire or promotion in the buying group, a job posting that signals the need, a category intent surge, a funding round, M&A, a regulatory filing, market expansion, or a complementary tool appearing in their stack. These are the engine of an account-based motion — each is a reason to reach the committee *now*, with context.
- **Warm-intro plays (2nd-party) — highest-leverage for enterprise.** Intro via an existing customer, a partner, an investor/advisor, or an employee connection. In complex enterprise, a warm path into the committee beats any cold sequence; run these first whenever available.
- **High-personalization plays (Tier-1 proactive) — these *are* classic 1:1 ABM.** Custom account resource page/microsite, executive-to-executive outreach, a personalized interactive demo or sales deck built around their use case, an invite to co-create content or speak at your event, and the small executive dinner. Reserve for Tier 1 — they don't scale, which is the point.
- **Buying-group / multi-thread plays — the committee spine.** A champion or economic buyer changing roles (follow them to the new account *and* re-secure the old one), and identifying a new decision-maker at an active account to multithread. These keep a deal from dying single-threaded.
- **Expansion plays (within won accounts) — land-and-expand.** Usage-spike upsell, multi-product expansion signals, QBR follow-up, NPS-promoter advocacy. New-logo ABM and expansion ABM share the same machinery; if the goal includes growing existing strategic accounts, run these.

**How to activate one** — for a fired signal, design a short sequence (don't improvise it live):

```
PLAY: [name]   SIGNAL: [what fired]   ACCOUNT/TIER: [name / T1–T2]
WHO: [which buying-group roles this targets]
SEQUENCE:
  Day 1  — [channel]: [message frame tied to the signal]
  Day 3  — [channel]: [value add — insight/asset, not a nudge]
  Day 7  — [channel]: [different angle or a different committee member]
  Day 14 — [channel]: [softer, multi-thread or warm-intro attempt]
PERSONALIZATION: [what makes this specific to this account + signal]
GOAL: [meeting with the economic buyer / committee coverage / opportunity]
```

Channels: LinkedIn DM or connection note · email · phone · warm intro · community post · direct mail · exec-to-exec note. **Stack plays when multiple signals co-occur** (e.g. funding round + a new VP hire in the buying group = a strong combined reason to engage, sequenced in priority order). And always tie the play back to the alignment SLA from the *Critical interactions* section: a fired signal is a marketing→sales handoff with a clock on it.

**The two highest-leverage plays (portable across tiers):**
- **The curated roundtable → content flywheel.** Invite 10–15 hand-picked executives to a private venue with a *neutral external moderator* (the trick that makes the conversation authentic — execs speak candidly when it isn't a vendor pitch). Record it → turn it into a high-value report (lead magnet) → run a follow-up webinar leveraging the participants' credibility to pull a wider audience → atomize into posts and sales ammunition. One high-effort asset powers many downstream activities. Run it 1:1 for Tier 1 (their exec in the room) or per-cluster for Tier 2.
- **High-touch events as a strategic priority.** For complex enterprise, physical events earn an outsized budget share. The work starts weeks before — pre-event outreach and relentlessly booking meetings, so your calendar is full before you arrive. Beyond the main hall, run **fringe events** (private lunches, dinners, happy hours) as controlled environments for deeper relationships. Follow-up feeds the flywheel and the CRM engagement score.

For named accounts, executive engagement is its own discipline (Burgess's *Executive Engagement Strategies*): peer-level conversations, business-issue framing over product, insight they can't get internally, and earning the right to the next meeting.

See `references/engagement-plays.md` for buying-group mapping, the event runbook, the roundtable→flywheel sequence, and the full per-tier play menus with role-by-role targeting.

### Critical interactions: who does what (sales × marketing)

ABM lives or dies on sales and marketing operating as one team. The most common failure mode is marketing running "ABM" as a campaign while sales runs its own parallel motion — two dashboards, no shared list, no shared number. Set the contract explicitly. This is a summary; `references/sales-marketing-alignment.md` has the full RACI, SLAs, and cadence.

**What marketing owns:** the target account list (built *with* sales, not handed to them), account and persona research delivered as sales-ready briefs, signal instrumentation and routing (signal → CRM alert → the rep, with the "why"), content and events per tier, programmatic air cover, and program measurement.

**What sales owns:** co-signing every name on the list, outreach and meetings, the account plan and multithreading inside the committee, qualifying and advancing opportunities, and feeding intelligence back (who's really in the room, what's changed, why a deal stalled).

**Where they must align — the hand-off seams that break programs:**
- **The account list** is a *joint* artifact. If sales didn't co-sign it, they won't work it. Build it together in Phase 3.
- **Signal → action SLA.** When marketing fires a signal alert, sales acts within an agreed window (e.g. 24–48h) — and reports back what happened. A signal nobody acts on is wasted spend; a play nobody measures can't improve.
- **Lead/account routing and follow-up.** Agree what "engaged" means and what sales does when an account crosses the threshold. No account should go dark between a marketing touch and a sales follow-up.
- **One shared dashboard, one shared number.** Both functions look at the same tiered list and the same engagement and pipeline data. If marketing and sales are looking at different reports, the program isn't aligned yet.
- **A recurring joint account review** (weekly or biweekly): same list, same data, decisions made together on tier moves, stalled accounts, and where to concentrate effort next.

Hand the deeper sales-side mechanics (multithreading, champion enablement, business-case construction) to a dedicated B2B sales skill if one is available; this skill owns the *coordination*, not the individual seller's craft.

### Phase 6 — Measure (3 Rs, leading → lagging)

Prove the program in stages: leading indicators to show it's on track early, lagging metrics to justify it to the C-suite. Don't make leadership wait two quarters for the first sign of life — instrument the leading metrics from day one.

**Suggest a concrete leading-metric set to track from the start** (these move first and tell you whether the engine is working before revenue lands):
- **Target-account engagement score** — a composite per account (coverage × seniority × recency × intent × depth); the single best early trend line. Rising on a lower tier = a promotion candidate; falling on Tier 1 = a relationship at risk.
- **Buying-group coverage** — % of the committee engaged per account, and at what seniority. Are you reaching the economic buyer and the technical gatekeeper, or just the champion?
- **Target-account web/content engagement** — traffic, content consumption, and return visits *from target accounts* (not total traffic).
- **Meetings booked with target-account roles** — especially first meetings with the economic buyer or business-line owner.
- **Demo/qualified-opportunity requests from the list.**
- **Signal-response rate and speed** — what % of fired signals sales acted on, and how fast (this measures the alignment SLA, not just demand).
- **Message resonance** — qualitative feedback on new positioning from real buyers, plus small-budget ad tests, before scaling spend.

Walk the user from the soft signals (resonance) to the hard funnel signals (meetings, coverage) so they have a dashboard that shows traction within weeks.

**Lagging** (business impact, the numbers the C-suite cares about): pipeline generated from target accounts, sales-cycle velocity vs. a non-ABM baseline, win rate vs. baseline, and — most importantly — **closed-won revenue** from the account list. Plus the other two Rs: relationship depth (seniority/breadth of engagement) and reputation (awareness/perception inside accounts, inbound intent from the list).

Avoid vanity metrics (raw clicks, generic MQL volume, total traffic). A well-known illustration: a company's website traffic *dropped* after pivoting to ABM, but quality rose and CAC fell ~60% — falling traffic was a feature, not a bug. Judge by account quality, not volume.

See `references/measurement.md` for the full metric tree, the account-engagement scoring model, and a C-suite reporting template.

## How to deliver

Match the output to what's asked:
- **"Should we do ABM?"** → confirm the Phase 0 intake inputs are in hand (especially ACV, cycle, and committee), then run Phase 1 (Qualify) honestly, give a clear yes/no with reasoning, and if yes, sketch the shape.
- **"Build an ABM program for [company]"** → work Phases 0–6 into a structured plan; the Phase 0 intake gate comes first — pull what's known from context/files/web, confirm what's already in hand, and ask only for the genuine gaps before designing rather than inventing specifics.
- **"Tier this list" / "design the 1:few" / narrower asks** → jump to the relevant phase, but sanity-check the upstream phases (a tiering with no qualification or ICP underneath is built on sand).

This skill owns the *thinking* — the account-based operating model. For adjacent work, lean on specialist skills where available rather than duplicating them: ICP sharpening, positioning and strategic narrative, signal-based play design, the sales activation/multithreading layer, executive-conversation tactics, and house formatting for any client-facing deck or doc. This skill is the conductor for the account-based motion; call the specialists for the parts they do better.
