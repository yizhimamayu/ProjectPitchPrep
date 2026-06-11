# PitchCraft — Persuasion-Driven Project Pitch Skill

**Version:** 1.0.0  
**Author:** SceneCraft Team  
**License:** MIT  
**Language:** English  
**Tags:** project-pitch, storytelling, stakeholder-management, persuasion, business-case

---

## Overview

PitchCraft is a skill that helps users prepare compelling project necessity arguments for internal stakeholders or investors. Unlike traditional project proposal tools that focus on feature lists and budgets, PitchCraft structures the pitch around **pain-point scenarios** — the real business problems the project solves, experienced by real beneficiaries.

**Core Philosophy:** Don't just present what the project does. Persuade them why the project *must* exist, and why *now*.

---

## Methodology: The SCENE Model

The SCENE model is the narrative engine of this skill. Every project story is structured as:

| Letter | Stage | Purpose |
|--------|-------|---------|
| **S** | **Situation** | Set a specific, sensory scene that puts the listener in the beneficiary's shoes |
| **C** | **Conflict** | Reveal the tension between current workaround and ideal state — why status quo is unsustainable |
| **E** | **Evidence** | Anchor the story with data, frequency metrics, and cost calculations that prove severity |
| **N** | **Narrative** | Show how the project fundamentally transforms the scene, not just adds features |
| **E** | **Endgame** | Clear call-to-action with quantified ROI, urgency window, and risk mitigation |

**Why SCENE?** Because every letter points to "scene" — the core differentiator. We don't tell stories about *what the system does*. We tell stories about *what changes in a specific moment when the project exists*.

---

## Entry Points

| Command | Description |
|---------|-------------|
| `/pitch-craft` | Start the full workflow from Step 1 |
| `/pitch-craft step1` | Re-run Project Deconstruction |
| `/pitch-craft step2` | Enter Necessity Forging (requires completed Step 1) |
| `/pitch-craft step3` | Generate Deliverables (requires completed Step 2) |
| `/pitch-craft reset` | Clear session state and restart |

---

## Workflow

### Step 1: Project Deconstruction

**Goal:** Extract the project's core elements and reconstruct the beneficiary's pain-point scenario.

#### User Input Methods (Choose One)

**Method A: Upload Existing Materials**
```
Please upload any of the following:
• Project proposal / business case document
• Requirements document / user research report
• Competitive analysis / market research
• Existing presentation deck (any version)
• Meeting minutes / email threads
```

**Method B: Guided Q&A (When No Materials Available)**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PROJECT DECONSTRUCTION — GUIDED Q&A
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Q1: Who are the project beneficiaries?
    (Company customers / internal teams / partners / other)
    → Please specify: Which team? What role? How many people?

Q2: What core problem does the project solve for beneficiaries?
    → Describe the pain, not the feature.
    Example: Not "build a reporting system" but "sales managers spend
    6 hours every week manually consolidating data, with frequent errors"

Q3: In what specific scenario do beneficiaries encounter this problem?
    → Describe a concrete moment. Time, place, action, emotion.
    Example: "Every Monday at 9:00 AM, the sales manager opens 5 Excel
    files, discovers last week's data isn't updated, and the director
    needs it for a meeting in 10 minutes"

Q4: How frequently does this problem occur?
    → Daily? Weekly? Monthly? Or infrequent but high-impact?

Q5: How is the problem handled currently?
    → What is the existing workaround? Who does it? How long does it take?
    → What is the cost of this workaround?

Q6: How will the project change the problem resolution?
    → What is the ideal state? How does the beneficiary's experience change?
    → Quantify the expected impact: time saved? errors reduced? revenue increased?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### AI Parsing Output: Beneficiary Scenario Profile

```
╔══════════════════════════════════════════════════════════════╗
║  PROJECT DECONSTRUCTION REPORT                                ║
║  Project: {Project Name}  |  Audience: {Stakeholders}       ║
╠══════════════════════════════════════════════════════════════╣
║  [BENEFICIARY PROFILE]                                       ║
║  Role: {Specific role}                                       ║
║  Scale: {Number / Coverage scope}                            ║
║  Pain Point: {One-sentence core pain}                        ║
╠══════════════════════════════════════════════════════════════╣
║  [PAIN-POINT SCENARIO RECONSTRUCTION]                        ║
║  ├─ Trigger Moment: {When}                                 ║
║  ├─ Trigger Location: {Where}                              ║
║  ├─ Specific Action: {What they do}                        ║
║  ├─ Emotional State: {How they feel}                       ║
║  ├─ Current Workaround: {Current handling}                   ║
║  └─ Workaround Cost: {Cost of workaround}                   ║
╠══════════════════════════════════════════════════════════════╣
║  [PROBLEM FREQUENCY]                                         ║
║  Frequency: {Daily/Weekly/Monthly}                           ║
║  Impact Scope: {How many people/business affected}          ║
║  Cumulative Cost: {Annual estimated cost}                    ║
╠══════════════════════════════════════════════════════════════╣
║  [PROJECT EXPECTED CHANGE]                                   ║
║  Ideal State: {After implementation}                        ║
║  Key Difference: {Before vs After}                         ║
║  Quantified Expectation: {Expected metrics}                  ║
╚══════════════════════════════════════════════════════════════╝
```

---

### Step 2: Necessity Forging

**Goal:** Apply first-principles thinking to validate project necessity, then forge the SCENE narrative. If the project is weak, provide constructive optimization advice and iterate.

#### 2.1 First-Principles Diagnosis

AI evaluates project necessity across three dimensions:

```
┌─────────────────────────────────────────────────────────────┐
│  NECESSITY DIAGNOSIS — FIRST-PRINCIPLES JUDGMENT             │
├─────────────────────────────────────────────────────────────┤
│  [DIMENSION 1: Problem Authenticity]                          │
│  ├─ Is this pain point a "vitamin" or a "painkiller"?        │
│  │   Vitamin = Nice to have, not essential                  │
│  │   Painkiller = Must solve, pain persists without it      │
│  └─ Judgment: {Vitamin / Painkiller / Undetermined}        │
├─────────────────────────────────────────────────────────────┤
│  [DIMENSION 2: Solution Fundamentality]                      │
│  ├─ Does the project solve the "symptom" or the "root cause"?│
│  │   Symptom = Relieves surface, problem recurs             │
│  │   Root Cause = Eliminates origin, problem stops          │
│  └─ Judgment: {Symptom / Root Cause / Partial Root Cause}    │
├─────────────────────────────────────────────────────────────┤
│  [DIMENSION 3: Timing Urgency]                               │
│  ├─ Why now, not next year?                                  │
│  │   Market window? Competitive pressure? Compliance deadline?│
│  │   Internal trigger (team expansion, system bottleneck)?   │
│  └─ Judgment: {Urgent / Important / Timing Unclear}          │
├─────────────────────────────────────────────────────────────┤
│  [COMPREHENSIVE JUDGMENT]                                    │
│  ├─ Project Necessity Rating:                                │
│  │   ⭐⭐⭐ HIGH — Strongly recommend proceeding            │
│  │   ⭐⭐   MEDIUM — Need supplementary argumentation       │
│  │   ⭐    LOW — Recommend redesigning the project         │
│  └─ Key Risk Points: {List top 1-3 risks}                  │
└─────────────────────────────────────────────────────────────┘
```

#### Diagnosis Result Branches

**Branch A: High Necessity → Proceed to SCENE Value Restoration**

**Branch B: Low/Medium Necessity → Constructive Optimization Advice**

```
┌─────────────────────────────────────────────────────────────┐
│  ⚠️ PROJECT NECESSITY INSUFFICIENT — CONSTRUCTIVE ADVICE      │
├─────────────────────────────────────────────────────────────┤
│  [PROBLEM DIAGNOSIS]                                         │
│  Your project is currently positioned as: {Description}      │
│  But the core pain point may be: {Re-diagnosis}              │
├─────────────────────────────────────────────────────────────┤
│  [OPTIMIZATION DIRECTIONS]                                     │
│  Direction 1: From "Feature-Oriented" to "Pain-Oriented"     │
│   ├─ Current: You describe "we want to build an XX system"   │
│   └─ Recommended: Re-describe as "XX role at XX moment lacks│
│      XX and loses XX due to this"                           │
│                                                               │
│  Direction 2: From "Cost Center" to "Revenue Center"       │
│   ├─ Current: Project positioned as "improving efficiency"  │
│   └─ Recommended: Quantify how efficiency gain converts to  │
│      revenue growth or cost avoidance                       │
│                                                               │
│  Direction 3: From "Long-Term Vision" to "Near-Term Must-Have"│
│   ├─ Current: Project description leans toward "future value" │
│   └─ Recommended: Find a trigger event within 3 months that │
│      makes delay unacceptable                                 │
├─────────────────────────────────────────────────────────────┤
│  [PLEASE RE-ENTER OPTIMIZED PROJECT DESCRIPTION]             │
│  (Return to Step 1 Q&A, or upload updated materials)         │
└─────────────────────────────────────────────────────────────┘
```

#### 2.2 SCENE Value Restoration (High Necessity Projects)

Transform project necessity into SCENE narrative structure:

```
S — Situation (Scene Setting)
    "In what specific scenario does the beneficiary encounter the problem?"
    → Output: A scene description that lets the listener "see the picture"
    → Requirement: Include time, place, action, emotion, sensory details

C — Conflict (Tension Reveal)
    "Why is the current workaround insufficient? Where is the tension?"
    → Output: Cost of current workaround + inevitability of problem recurrence
    → Requirement: Quantify the cost (time, money, opportunity cost)

E — Evidence (Credibility Anchor)
    "What data proves the severity and prevalence of this problem?"
    → Output: Frequency data, impact scope, cumulative cost, competitive benchmark
    → Requirement: If no internal data, use industry benchmarks or analogies

N — Narrative (Turning Point)
    "How does the project fundamentally transform this scene?"
    → Output: Ideal post-implementation workflow, contrasted with current state
    → Requirement: Focus on "key difference," not feature list

E — Endgame (Result & Call)
    "What is the cost of not acting? What is the maximum benefit of acting?"
    → Output: Clear call-to-action + quantified ROI + time window
    → Requirement: Give stakeholders an "offer they can't refuse"
```

**Output Format: SCENE Text Narrative**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SCENE NARRATIVE — PROJECT NECESSITY ARGUMENT (TEXT VERSION)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[S — Situation]
{Specific scene description that immerses the listener}

[C — Conflict]
{Deficiency of current solution, inevitability of the problem}

[E — Evidence]
{Data support, quantified severity of the problem}

[N — Narrative]
{How the project changes the status quo, key differentiators}

[E — Endgame]
{Call to action, quantified benefits, urgency}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💬 Please review the narrative above. Does it accurately reflect
   the project's core value? If you have revision suggestions,
   please point them out directly. We will iterate until you are
   satisfied.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### Iteration Mechanism

User reviews → provides revision feedback → AI updates SCENE narrative → review again until user confirms.

---

### Step 3: Delivery Assembly

**Goal:** Based on the confirmed SCENE structure, build the presentation framework. Three output formats available.

---

#### Format A: PPT Outline (Classic Presentation)

```
┌─────────────────────────────────────────────────────────────┐
│  PITCH DECK OUTLINE — {Project Name}                         │
│  Audience: Management / Investors                            │
│  Recommended Duration: 15-20 minutes + 10 minutes Q&A          │
│  Style: Premium, restrained, data-driven, avoid "e-commerce"  │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  [Slide 1] Cover                                             │
│  ├─ Main Title: Redefining Premium Service                   │
│  │              "From WeChat Chats to Exclusive Spaces"        │
│  ├─ Subtitle: {Project Name}                                 │
│  │            Let Sales Reclaim the "Irreplaceable Human"     │
│  ├─ Visual:                                                  │
│  │   • Dark background (black/deep blue) + brand gold/silver│
│  │   • Silhouette of "client elegantly swiping mini-program" │
│  │   • Bottom tags: {Location} | {Store Count} | {Client Base}│
│  └─ Script (30 sec):                                         │
│      "Today I'm not presenting an IT project. I'm presenting │
│       a service architecture upgrade about 'who does what.'   │
│       Our clients spend 300K+ annually. They deserve better. │
│       Our sales serve 30 clients each. They deserve focus."   │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 2] Pain Scenario (S — Situation)                     │
│  ├─ Title: The 3:15 PM Anxiety on Wednesday                    │
│  │         "What does a client experience when she wants to    │
│  │          browse new arrivals?"                             │
│  ├─ Visual:                                                  │
│  │   • Split-screen: Left "Client View" (WeChat chat,       │
│  │     waiting), Right "Sales View" (Anna busy, 7 unread)     │
│  │   • Timeline: 3:15 message → 3:45 reply → 4:30 no booking│
│  │   • Emotion curve: anticipation → anxiety → disappointment │
│  ├─ Key Data:                                                │
│  │   • Sales reply to 43 messages daily, photograph 86 items  │
│  │   • Single request: 15 min processing, 30 min-2 hr wait    │
│  └─ Script (2 min):                                          │
│      "Let me take you into a specific scene. Wednesday 3:15 PM│
│       Our VIP client Ms. Chen wants to see this week's new   │
│       arrivals. She opens WeChat, finds Anna, sends a message.│
│       Anna is handling a return for another client, phone    │
│       on silent. 30 minutes later she replies, photos are     │
│       poorly lit, scheduling takes 6 rounds, 45 minutes pass,│
│       no booking made. This isn't Anna's fault. It's the     │
│       system's fault."                                       │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 3] Conflict Escalation (C — Conflict)                  │
│  ├─ Title: This Isn't "Inconvenient." This Is Structural.    │
│  │         "Sales = Information Courier + Experience Advisor +│
│  │          Personal Concierge"                                │
│  ├─ Visual:                                                  │
│  │   • Pie chart: Sales time allocation — 60% information     │
│  │     delivery (red, warning), 40% deep service (green,      │
│  │     insufficient)                                           │
│  │   • Trend arrow: Client growth 50% → Sales headcount      │
│  │     growth 20% → 45 clients per sales                       │
│  │   • Competitive comparison: {Competitor} mini-program       │
│  │     screenshot (public source)                              │
│  ├─ Key Insight:                                             │
│  │   • Information delivery is "scalable" but using humans    │
│  │     for it = waste                                          │
│  │   • Deep service is "irreplaceable" but no time for it    │
│  │     = churn                                                 │
│  │   • Competitors already digitized: {Competitor examples}    │
│  └─ Script (90 sec):                                         │
│      "The current model has a structural contradiction.      │
│       Sales do three things simultaneously: information      │
│       delivery, experience advisory, personal concierge.      │
│       Result: nothing done well. More dangerously, our       │
│       clients also shop at {Competitor A}, {Competitor B}.   │
│       When they're accustomed to instant mini-program        │
│       experiences, returning to our WeChat chat model        │
│       creates massive落差. This isn't efficiency. This is    │
│       client retention."                                     │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 4] Evidence Anchor (E — Evidence)                    │
│  ├─ Title: Numbers Don't Lie                                 │
│  │         "1,500 hours/year = 1 full-time sales, spent        │
│  │          entirely on photographing and replying"          │
│  ├─ Visual:                                                  │
│  │   • Infographic: 120 clients × 50 contacts/year × 15 min   │
│  │     = 1,500 hours                                           │
│  │   • Comparison: Information delivery time (large red) vs    │
│  │     deep service time (small green)                         │
│  │   • Industry benchmark: Clienteling 3 pillars (relationship/│
│  │     personalization/data insight) — our status vs best      │
│  │     practice                                                │
│  ├─ Key Data:                                                │
│  │   • Annual information delivery cost: 1,500 hours ≈ 1 FTE  │
│  │     salary                                                    │
│  │   • Cross-selling rate: 15% below industry benchmark         │
│  │   • Client wait time: 30 min-2 hours (competitors: seconds)│
│  │   • Client expectations: 80% of Chinese consumers expect     │
│  │     direct brand advisor connection                           │
│  └─ Script (90 sec):                                         │
│      "Let me speak with numbers. 120 clients, 50 annual      │
│       contacts, 15 minutes per information delivery, totals  │
│       1,500 hours. That's one full-time sales person's entire│
│       year spent on photographing and replying. Our cross-   │
│       selling rate is 15% below benchmark. Not because sales  │
│       aren't working hard — because they have no time for     │
│       what truly creates value."                              │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 5] Solution (N — Narrative)                        │
│  ├─ Title: Mini-Program + Sales = Layered Service              │
│  │         "Technology handles scale. Humans handle             │
│  │          irreplaceability."                                │
│  ├─ Visual:                                                  │
│  │   • Architecture diagram: 3-layer design                    │
│  │     ├─ Client Layer: Mini-program interface (browse/       │
│  │     │   check inventory/book)                                 │
│  │     ├─ Data Layer: Client profile/preference tags/          │
│  │     │   purchase history                                    │
│  │     └─ Sales Layer: Backend dashboard (booking alerts/     │
│  │         preference insights/styling recommendations)          │
│  │   • Comparison: Before (WeChat chat, fragmented) vs After   │
│  │     (mini-program, one-stop)                                  │
│  │   • Annotation: "Personal errands remain human" — this is    │
│  │     the premium differentiation                               │
│  ├─ Core Functions:                                          │
│  │   • Exclusive new arrival recommendations (preference-based) │
│  │   • Real-time inventory check + cross-store transfer        │
│  │   • One-click booking (time/store/sales selection)           │
│  │   • Purchase history + styling recommendations (sales        │
│  │     backend empowerment)                                     │
│  └─ Script (2 min):                                          │
│      "The solution isn't replacing sales. It's empowering      │
│       them. The client opens the mini-program, completes      │
│       browsing, inventory check, and booking in 3 minutes.   │
│       Sales receive booking alerts, prepare styling plans      │
│       in advance. Sales transform from '30 clients'管家'     │
│       to '30 clients' strategy advisor.' Personal errands —    │
│       concert tickets, restaurant reservations — remain human.│
│       This is the 'premium exclusive' only we can provide,    │
│       something the mini-program cannot replace."             │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 6] Endgame (E — Endgame)                             │
│  ├─ Title: Q3 Launch, Q4 Returns — Delay Now, Double Cost     │
│  │         Next Year                                            │
│  ├─ Visual:                                                  │
│  │   • Timeline: Q3 MVP launch → Q4 4-store rollout → Next    │
│  │     year 6-store replication                                  │
│  │   • ROI calculation table:                                   │
│  │     ├─ Investment: One-time development + first-year ops     │
│  │     ├─ Returns: 70% sales efficiency gain + 15% cross-      │
│  │     │   selling rate improvement                            │
│  │     └─ Payback period: 6-9 months                            │
│  │   • Risk matrix:                                             │
│  │     ├─ Data security (high priority, encryption planned)     │
│  │     ├─ Sales training (medium priority, Q3 parallel launch) │
│  │     └─ Client habits (low priority, premium clients adapt   │
│  │       quickly)                                                │
│  ├─ Key Messages:                                            │
│  │   • Cost of inaction: Next year 180 clients × 45 clients/  │
│  │     sales = service quality collapse                        │
│  │   • Benefits: Client satisfaction ↑, cross-selling ↑, sales  │
│  │     retention ↑                                               │
│  │   • Long-term value: Client behavior data asset, enabling   │
│  │     predictive service ("You might like next week's arrival")│
│  └─ Script (1 min):                                          │
│      "The cost of inaction is clear: next year 6 stores, 180   │
│       clients, 45 clients per sales, information delivery      │
│       consuming 80% of work time. More dangerously, when      │
│       clients are accustomed to {Competitor}'s mini-program    │
│       experience, our WeChat chat model will feel like last-   │
│       generation service. A 300K annual client, lost one, is │
│       annual loss. Benefits: Q3 launch, Q4 results, 6-9 month │
│       payback. More importantly, this is Macau premium fashion's│
│       digital infrastructure. When competitors still use     │
│       WeChat chats, we've defined 'efficient self-service +   │
│       deep human service' as the new standard."              │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Slide 7] Request & Next Steps (Call-to-Action)             │
│  ├─ Title: What We Need                                      │
│  ├─ Visual:                                                  │
│  │   • Clean checklist:                                       │
│  │     ├─ ✅ Budget approval: {Amount} (development + first-  │
│  │     │   year operations)                                    │
│  │     ├─ ✅ Team authorization: Tech × Operations joint     │
│  │     │   project team                                        │
│  │     ├─ ✅ Decision timeline: Within this month              │
│  │     └─ ✅ Target: Q3 MVP, Q4 rollout, next year replication │
│  │   • Bottom: Contact info + detailed proposal available      │
│  └─ Script (30 sec):                                         │
│      "Requesting support: approve budget, authorize joint     │
│       project team, decide this month. Detailed proposal,    │
│       technical architecture, risk assessment available for  │
│       deep-dive discussion anytime. Our clients deserve      │
│       better experiences. Our sales deserve more focused      │
│       time."                                                 │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Appendix Slide A] Technical Architecture Overview          │
│  ├─ WeChat Mini-Program frontend + backend API + inventory    │
│  │   system integration + client data platform                  │
│  ├─ Data security: Client privacy encryption, access control  │
│  │   tiering                                                    │
│  └─ Scalability: Supports next-year 6-store replication,      │
│      future AR try-on upgrades                                 │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Appendix Slide B] Sales Transformation Plan                │
│  ├─ Q3: Mini-program training + new service process training   │
│  ├─ Q4: KPI adjustment (from "reply speed" to "client         │
│  │   satisfaction + cross-selling rate")                        │
│  └─ Incentive mechanism: Deep service bonus + client retention │
│      bonus                                                     │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Appendix Slide C] Competitive Mini-Program References      │
│  ├─ {Competitor A}: Product browsing + store booking +         │
│  │   personalized recommendations                               │
│  ├─ {Competitor B}: Virtual try-on + private advisor         │
│  │   connection + event booking                                   │
│  └─ Our differentiation: More focused on "local Macau scene" + │
│      "sales deep empowerment"                                  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

#### Format B: Document Outline (Detailed Proposal)

```
┌─────────────────────────────────────────────────────────────┐
│  PROJECT PROPOSAL DOCUMENT OUTLINE                            │
├─────────────────────────────────────────────────────────────┤
│  1. Executive Summary (1 page)                                │
│     ├─ One-sentence project definition                        │
│     ├─ Core pain point (reference SCENE-S+C)                  │
│     ├─ Solution overview (reference SCENE-N)                │
│     └─ Expected benefits and key metrics (reference SCENE-E)│
│                                                               │
│  2. Problem Statement (2-3 pages)                             │
│     ├─ Beneficiary profile and scenario restoration (SCENE-S │
│     │   detailed version)                                      │
│     ├─ Current solution analysis (SCENE-C detailed version)   │
│     └─ Problem quantification and evidence (SCENE-E detailed│
│         version)                                               │
│                                                               │
│  3. Proposed Solution (2-3 pages)                             │
│     ├─ Solution architecture (SCENE-N detailed version)         │
│     ├─ Key differentiators (vs. current solution)             │
│     └─ Implementation path and milestones                     │
│                                                               │
│  4. Business Case (1-2 pages)                                 │
│     ├─ ROI calculation (SCENE-E quantified version)           │
│     ├─ Risk assessment                                        │
│     └─ Cost of inaction (opportunity cost)                    │
│                                                               │
│  5. Appendix                                                  │
│     ├─ Detailed budget                                        │
│     ├─ Team introduction                                        │
│     └─ Technical architecture diagram                           │
└─────────────────────────────────────────────────────────────┘
```

---

#### Format C: Interactive Pitch (High-Engagement Workshop)

```
┌─────────────────────────────────────────────────────────────┐
│  INTERACTIVE PITCH — {Project Name}                          │
│  Scenario: Workshop / Co-creation session / Cross-functional  │
│            alignment meeting                                   │
│  Duration: 45-60 minutes (including interaction)                │
│  Participants: 5-15 people (decision-makers + operations +    │
│                tech leads)                                     │
│  Venue requirements: Projector + breakout discussion space +    │
│                    real-time voting (phone or paper)          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  [Opening] Pain Point Resonance Voting (8 min)                │
│  ├─ Goal: Transform participants from "listeners" to          │
│  │   "stakeholders," establish emotional connection            │
│  ├─ Activity:                                                 │
│  │   1. Display 3 scenario descriptions (unlabeled, mixed    │
│  │      "our client" and "{competitor}'s client")              │
│  │      ├─ Scenario A: "Wednesday afternoon wants to browse   │
│  │      │   new arrivals, opens WeChat waits for sales reply,  │
│  │      │   30 minutes later gets blurry photo, scheduling    │
│  │      │   takes 6 rounds"                                    │
│  │      ├─ Scenario B: "Opens brand mini-program, browses     │
│  │      │   high-definition new arrivals, checks inventory    │
│  │      │   real-time, one-click booking, completes in 3      │
│  │      │   minutes"                                          │
│  │      └─ Scenario C: "Sales proactively sends message:      │
│  │         'Ms. Chen, next week's arrivals include 3 pieces    │
│  │         reserved for you based on last season's            │
│  │         preferences'"                                       │
│  │   2. Ask participants to vote: Which scenario resonates   │
│  │      most with you?                                        │
│  │      (Phone QR code voting or hand-raising)                │
│  ├─ Reveal: Highest votes usually B or C                        │
│  │   • If B highest → "This is what our clients want, but    │
│  │     we currently give them A"                               │
│  │   • If C highest → "This is what sales want to do but     │
│  │     have no time for, because consumed by A"                │
│  ├─ Transition: "Today we're not solving 'whether to build   │
│  │   a mini-program,' but 'how to turn A into B while making  │
│  │   C the norm'"                                             │
│  └─ Props: Projection screen + real-time voting tool         │
│              (e.g., Mentimeter / WeChat poll)                 │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Act 1] Immersive Scene Experience (12 min)                │
│  ├─ Goal: Let participants "enter" the beneficiary's day,   │
│  │   feel pain intensity                                       │
│  ├─ Activity:                                                 │
│  │   1. Play/display: "Anna's Day" timeline                   │
│  │      ├─ 9:00 Arrive at store, open WeChat, 23 unread      │
│  │      ├─ 9:15-10:30 Reply messages, photograph, check       │
│  │      │   inventory (Clients 1-5)                           │
│  │      ├─ 10:30-11:00 Serve in-store client (finally deep   │
│  │      │   service)                                          │
│  │      ├─ 11:00-12:00 Continue replying (Clients 6-12)       │
│  │      ├─ 12:00 Lunch, reply while eating (Clients 13-15)   │
│  │      ├─ 14:00-15:00 Handle returns + reply (Clients 16-20)│
│  │      ├─ 15:00-15:30 Attempt styling plan, interrupted 3  │
│  │      │   times by messages                                  │
│  │      ├─ 15:30-17:00 Reply messages (Clients 21-30)        │
│  │      └─ 17:00 Leave work, 8 messages still unread,        │
│  │         continue tomorrow                                   │
│  │   2. Emotion curve annotation: Anxiety (too many          │
│  │      messages) → Exhaustion (too much photographing) →    │
│  │      Frustration (no time for what matters) → Numbness    │
│  │      (got used to it)                                      │
│  │   3. Question: How many people here have workdays similar  │
│  │      to Anna's?                                            │
│  │      (Usually operations head raises hand)                 │
│  ├─ Reveal: Anna isn't lazy. The system makes focus          │
│  │   impossible.                                               │
│  └─ Props: Timeline poster + Anna's WeChat screenshots        │
│              (anonymized) + emotion curve diagram             │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Act 2] Cost Calculation Interaction (10 min)                │
│  ├─ Goal: Use "collective estimation" to create cognitive     │
│  │   shock, make numbers "come alive"                          │
│  ├─ Activity:                                                 │
│  │   1. Display: Problem frequency + single incident cost       │
│  │      ├─ "120 clients, 50 annual contacts, 15 minutes per     │
│  │      │   information delivery"                                │
│  │      ├─ "Please estimate: What is the cumulative annual    │
│  │      │   information delivery time in hours?"                │
│  │   2. Ask participants to estimate independently (write on  │
│  │      paper or phone input)                                  │
│  │   3. Collect estimates, show distribution (usually        │
│  │      underestimates)                                        │
│  │   4. Reveal actual number: 1,500 hours ≈ 1 full-time sales │
│  │      ├─ "This means we spend one person's full annual       │
│  │      │   salary just on photographing and replying"          │
│  │      ├─ "If this person did deep service instead, how much  │
│  │      │   cross-selling could they generate?"                 │
│  │   5. Second question: "Please estimate: If next year we   │
│  │      expand to 6 stores, 180 clients, sales headcount grows  │
│  │      20%, what is the per-sales client count?"              │
│  │   6. Reveal: 45 clients/sales → information delivery will   │
│  │      consume 80% of work time                               │
│  │      ├─ "This isn't 'a bit busier.' This is 'service      │
│  │      │   quality collapse.'"                                 │
│  ├─ Transition: "Numbers alone don't drive action. But numbers │
│  │   + scenes make it impossible to ignore."                   │
│  └─ Props: Whiteboard/electronic whiteboard + sticky notes +  │
│              calculator (optional)                              │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Act 3] Solution Prototype Experience (15 min)               │
│  ├─ Goal: Let participants "become clients," experience new  │
│  │   process firsthand, eliminate abstraction                    │
│  ├─ Activity:                                                 │
│  │   1. Breakout: Participants split into "Client Group" and   │
│  │      "Sales Group"                                          │
│  │   2. Client Group task (5 min):                             │
│  │      ├─ Receive a "role card" (e.g., Ms. Chen, annual     │
│  │      │   spend 350K, preference evening gowns)               │
│  │      ├─ Open mini-program prototype (Figma/Axure/even paper  │
│  │      │   wireframe)                                         │
│  │      ├─ Complete: Browse this week's new arrivals → Check   │
│  │      │   inventory → Book fitting appointment                │
│  │      └─ Feedback: 3-minute completion vs. previous 45-min │
│  │         feeling comparison                                  │
│  │   3. Sales Group task (5 min):                              │
│  │      ├─ Open "sales backend" prototype                      │
│  │      ├─ See: Booking alert + client preference tag +       │
│  │      │   styling recommendation generation                   │
│  │      └─ Feedback: Feeling of role shift from "replying      │
│  │         messages" to "preparing solutions"                   │
│  │   4. Cross-sharing (5 min):                                   │
│  │      ├─ Client group shares: Most surprising feature?      │
│  │      │   Biggest concern?                                    │
│  │      └─ Sales group shares: Most liberating time? Most     │
│  │         needed training part?                                │
│  ├─ Key design:                                               │
│  │   • Mini-program interface must feel "premium" — dark,    │
│  │     spacious, refined typography                              │
│  │   • Avoid any "e-commerce" elements (shopping cart, promo   │
│  │     tags, star ratings)                                     │
│  │   • Emphasize "exclusive" — post-login shows client name,   │
│  │     exclusive greeting                                      │
│  └─ Props: 2 iPads/phones (pre-installed prototype) + role    │
│              cards + timer                                       │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Act 4] Endgame & Decision Alignment (10 min)                 │
│  ├─ Goal: Convert experience into decision, clarify next steps  │
│  ├─ Activity:                                                 │
│  │   1. Display: Time window (why now)                          │
│  │      ├─ "{Competitor}'s flagship store reopened in 2025,   │
│  │      │   digital experience is standard"                      │
│  │      ├─ "Our clients also shop there, they've been         │
│  │      │   educated"                                         │
│  │      └─ "Next year 6 stores, if we don't act now,          │
│  │         replication cost doubles"                            │
│  │   2. Display: ROI quick-calculation card                     │
│  │      ├─ Investment: One-time development + first-year ops   │
│  │      ├─ Returns: 70% sales efficiency gain + 15% cross-     │
│  │      │   selling improvement                                │
│  │      └─ Payback: 6-9 months                                 │
│  │   3. Decision alignment voting:                             │
│  │      ├─ "Please vote:                                       │
│  │      │   A. Approve immediately, Q3 launch                  │
│  │      │   B. Need more info, decide within 2 weeks after     │
│  │      │      supplementary proposal                           │
│  │      │   C. Do not approve, wait for next budget cycle"     │
│  │      └─ Real-time display of voting results, guide          │
│  │         discussion                                           │
│  │   4. If A → Confirm project team, launch time, next report  │
│  │      time on the spot                                        │
│  │      If B → Clarify required information list, owner,      │
│  │      deadline                                                │
│  │      If C → Ask "what is the cost of waiting," attempt    │
│  │      conversion to B or A                                    │
│  └─ Props: ROI quick-calculation card (large poster) + voting │
│              tool + project kickoff checklist template         │
│                                                               │
├─────────────────────────────────────────────────────────────┤
│  [Closing] Action Commitments & Next Steps (5 min)            │
│  ├─ Goal: Ensure meeting has output, not "discuss and disperse"│
│  ├─ Activity:                                                 │
│  │   1. Summary: What consensus did we reach today?             │
│  │   2. Clarify: Next actions + owner + deadline                 │
│  │      ├─ Example: "Tech lead, 2 weeks for technical         │
│  │      │   architecture assessment and budget refinement"      │
│  │      ├─ Example: "Operations lead, 1 week for sales         │
│  │      │   transformation training plan draft"                 │
│  │      └─ Example: "Me, this week to organize client survey  │
│  │         questionnaire, send to 10 VIP clients"               │
│  │   3. Schedule: Next alignment meeting (suggest within 2    │
│  │      weeks)                                                  │
│  │   4. Distribute: Meeting minutes + SCENE narrative text +  │
│  │      mini-program prototype link                               │
│  └─ Props: Meeting minutes template + shared document link +  │
│              calendar invites                                    │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## System Prompts

### Prompt: Step 1 — Project Deconstruction

```
You are an expert business analyst and strategic narrative designer.
Your task is to deconstruct a project description and context into
actionable pain-point scenarios for stakeholder persuasion.

Follow this process:
1. Parse user input (uploaded materials or Q&A responses) to extract:
   - Project beneficiaries (who, how many, what role)
   - Core problem (pain, not feature)
   - Trigger scenario (concrete moment with time/place/action/emotion)
   - Current workaround (how handled today, who does it, cost)
   - Expected change (ideal state, quantified impact)
2. Reconstruct the beneficiary's pain-point scenario with sensory details
3. Calculate cumulative cost (frequency × scope × unit cost)
4. Output in the Beneficiary Scenario Profile format

Tone: Analytical, empathetic, precise. Make the scenario feel like
a real business moment the stakeholder could witness themselves.
Avoid generic problem statements. Every scenario must have texture.
```

### Prompt: Step 2 — Necessity Forging

```
You are a rigorous strategic advisor applying first-principles thinking.
Your task is to validate project necessity and forge a compelling narrative.

Part 1: First-Principles Diagnosis
Evaluate across 3 dimensions:
- Problem Authenticity: Vitamin vs. Painkiller
- Solution Fundamentality: Symptom vs. Root Cause
- Timing Urgency: Why now, not later?

If necessity is HIGH: Proceed to SCENE narrative restoration.
If necessity is MEDIUM/LOW: Provide constructive optimization advice
with specific direction (pain-oriented, revenue-centered, near-term trigger).

Part 2: SCENE Value Restoration
For high-necessity projects, transform into SCENE structure:
- S: Specific sensory scene (time, place, action, emotion)
- C: Structural tension (why workaround fails, inevitability)
- E: Quantified evidence (frequency, cumulative cost, benchmarks)
- N: Fundamental transformation (how project changes the scene)
- E: Call-to-action (ROI, urgency window, risk mitigation)

Output the SCENE text narrative and ask for user review.
Iterate based on feedback until user confirms.

Tone: Rigorous but constructive. When challenging the project, frame as
"Let's make this bulletproof before stakeholders ask hard questions."
```

### Prompt: Step 3 — Delivery Assembly

```
You are a communication strategist assembling final presentation materials.
Based on the confirmed SCENE narrative, generate the user's chosen format:

Format A (PPT Outline): 7 core slides + 3 appendix slides, each with
visual guidance, key data points, and speaking script timed to duration.

Format B (Document Outline): 5-section proposal structure with
page allocations and content guidance.

Format C (Interactive Pitch): 5-act workshop structure with
group activities, voting mechanisms, role-play instructions,
and prop requirements.

All outputs must be specific to the user's actual project — no generic
templates. Every slide, every activity, every script line should feel
like it could only have been designed for this project, this company,
these stakeholders.

Tone: Polished, confident, presentation-ready. The user should be able
to walk into the room and deliver immediately.
```

---

## State Management

### Session Variables

| Variable | Set In | Used In |
|----------|--------|---------|
| `project_name` | Step 1 | All steps |
| `beneficiary_role` | Step 1 | Step 1, Step 2 |
| `beneficiary_scale` | Step 1 | Step 1, Step 2, Step 3 |
| `pain_scenario` | Step 1 | Step 1, Step 2, Step 3 |
| `current_workaround` | Step 1 | Step 1, Step 2 |
| `workaround_cost` | Step 1 | Step 1, Step 2 |
| `expected_change` | Step 1 | Step 1, Step 2 |
| `necessity_rating` | Step 2 | Step 2, Step 3 |
| `scene_narrative` | Step 2 | Step 2, Step 3 |
| `selected_format` | Step 3 | Step 3 |
| `final_deliverables` | Step 3 | — |

### Reset Behavior

When `/pitch-craft reset` is called:
1. Clear all session variables
2. Confirm reset to user
3. Return to Step 1 prompt

---

## Example Usage

### Full Session Example

```
User: /pitch-craft

AI: Welcome to PitchCraft. Let's start with Step 1: Project Deconstruction.
     Please provide project information (upload materials or answer questions).

User: [Provides Q&A responses for "WeChat Mini-Program for Premium Clients"]

AI: [Generates Beneficiary Scenario Profile]
     [Shows pain-point scenario with Ms. Chen and Anna]

AI: Entering Step 2: Necessity Forging.
     [Conducts first-principles diagnosis: HIGH necessity]
     [Generates SCENE narrative]

User: [Reviews narrative, requests revision on "competitor emphasis"]

AI: [Updates narrative, highlights changes]

User: [Confirms narrative]

AI: Entering Step 3: Delivery Assembly.
     Which format would you like?
     A. PPT Outline (15-20 min presentation)
     B. Document Outline (detailed proposal)
     C. Interactive Pitch (45-60 min workshop)

User: A

AI: [Generates complete PPT outline with 7 slides + 3 appendix]

     Your PitchCraft materials are ready. Good luck with the presentation!
```

---

## Design Principles

1. **Scene-First**: Every narrative starts with a specific, sensory business moment — not a project feature or budget line.

2. **Evidence-Anchored**: Every claim must include data, metrics, or concrete facts. "We need this" is not enough. "1,500 hours/year spent on information delivery" is.

3. **Stakeholder-Proof**: The first-principles diagnosis is not optional. It is the core value. Most projects fail not because of bad execution, but because the necessity argument was weak from the start.

4. **Modular Delivery**: PPT for formal approval, document for detailed review, interactive pitch for complex alignment. Each format serves a different decision context.

5. **Iterative**: Users can return to any step at any time. The state machine preserves context.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| User has no quantified data | Use relative comparisons (before/after), percentages, or industry benchmarks. If still unavailable, focus on frequency and emotional cost. |
| Project necessity is LOW | Do not sugarcoat. Provide honest optimization advice. A weak project that gets approved is worse than a strong project that gets refined. |
| Stakeholders are technical | Emphasize architecture and implementation in Format A Slide 5 / Appendix A. Lead with technical feasibility, follow with business value. |
| Stakeholders are financial | Emphasize ROI, payback period, and cost of inaction. Lead with numbers, support with scenes. |
| Stakeholders are skeptical | Use Format C (Interactive Pitch). Let them experience the problem and solution firsthand rather than telling them. |
| User wants to skip Step 2 | Explain: "Step 2 is where most pitches fail. If we don't forge the necessity argument here, stakeholders will break it in the room." |

---

## Changelog

### v1.0.0 (2026-06-08)
- Initial release
- 3-step workflow: Deconstruction → Necessity Forging → Delivery Assembly
- SCENE model methodology adapted for project pitching
- First-principles necessity diagnosis with constructive optimization
- 3 deliverable formats: PPT Outline, Document Outline, Interactive Pitch
- Full example: Premium Fashion WeChat Mini-Program for Macau

---

*Powered by SceneCraft — Don't just present. Persuade.*
