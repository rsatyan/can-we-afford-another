# Can We Afford Another?

**A Claude Skill that stress-tests the four hardest financial decisions parents face in 2026 — before they make them.**

Most "cost of raising a child" calculators give you a giant number with no context. This one tells you the breaking-point month, the three specific levers that change it, and the archetype of risk you're actually carrying.

> *"77% of parents say the actual cost of raising a kid exceeded what they planned for. 64% have gone into debt for their children. The conversation is happening — silently, badly, alone."*
> — LendingTree 2025 Parent Cost Survey

The research: parents in 2026 are running this calculation in their heads at 11pm and not sharing the answer with anyone. Not their spouse. Not their friends. Definitely not their advisor (most don't have one). The gap between "I'm worried" and "we have a plan" is the most under-served conversation in middle-class household finance. This skill is built to close it.

---

## What it does

You tell the skill what you're weighing in a 10-minute conversational interview. It generates five deliverables tuned to your specific situation — designed so you can absorb them in the order you'll actually use them.

| Deliverable | What you get | When to use |
| --- | --- | --- |
| **Verdict.md** | Personalized 700-word read with verdict, breaking-point month, three specific levers, and archetype | Read first. 2 minutes. |
| **Decision_Simulator.html** | Interactive client-side tool with your numbers pre-loaded; drag the levers to see what changes | When you want to play with the math |
| **Archetype_Card.html** | Single-page identity card, magazine-cover aesthetic, screenshot-friendly | Share with your partner, save for reference |
| **This_Week.md** | Five concrete actions for the next seven days, with paste-ready email templates | When you want to start moving |
| **The_Talk.md** | 60-second pitch + six questions for one date-night conversation | Date night. Money talk. |

Covers four scenarios:

- **Another kid** — The most-asked. Year two is the year that matters, not year one.
- **Mom moves in (parent care)** — The silent killer. Cash flow works; retirement math doesn't.
- **AI layoff** — Pre-positioning matters more than recovery. Three-year event, not six-month.
- **Bigger house** — The honest answer for most pandemic-rate holders is: stay and renovate.

---

## See it in action

A condensed sample interaction. Full worked examples for all four scenarios in [`examples/sample-interactions.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/examples/sample-interactions.md) and in the [[Worked Examples]] wiki page.

### The interview (excerpt)

> **User:** Can my husband and I afford another kid?
>
> **Skill:** Happy to help you stress-test that. Quick interview first. What are your first names?
>
> **User:** Jess and Marco.
>
> **Skill:** Where are you (metro / state)? Calibrates daycare and cost-of-living.
>
> **User:** Allegheny County, PA.
>
> *[Skill continues: ages, kids, household income, fixed expenses, emergency fund, credit cards, mortgage rate-lock year, AI exposure, aging parents, anything important.]*

### The output (excerpt from `Verdict.md`)

```
# Can you afford another kid, Jess?

Allegheny County, PA · April 2026

---

## Probably yes. Three conditions.

You've got more breathing room than most $200k families think they have. About
$1,850/month of slack between income and fixed costs. The pandemic-rate mortgage
is doing real work — saving you roughly $1,100/month versus what new buyers pay
today 🟡.

Year one runs about $23,000 above your current life. Hospital, baby gear,
leave-time income gap, half a year of infant daycare. Your $18k emergency fund
covers most of it. The rest lands on credit cards. That's survivable.

## Year two is the year that matters

By month 14, three things land in the same window:

1. The infant moves to full-time daycare. You're now paying ~$40k/year for two
   kids in care.
2. Your 2019 Civic stops working for two car seats.
3. The emergency fund is gone or close to it.

That's the pinch point. Not the math itself. The convergence.

## The three moves that change it

1. Stretch the Civic eighteen months.
2. Marco asks HR about paid leave (~27% of US workers have employer-provided
   paid leave; most companies don't advertise it 🟢).
3. Find $200/month you don't actually need.

Do all three and you're fine. Skip any one and you're closer to the 64%
of parents in debt for their kids than feels comfortable.

## Your archetype

### The One-Emergency-Away Family

You can handle another kid. You can't handle another kid AND a transmission
repair AND a surprise vet bill in the same quarter.
```

**What a typical "cost of a kid" calculator would have done:** given you a number and shrugged. The skill caught the year-2 convergence pattern, the three specific levers that change it, and named the structural risk shape (the One-Emergency-Away archetype) the family is actually carrying.

---

## Install

Two options:

### Option A — packaged skill

1. Download [`dist/can-we-afford-another.zip`](https://github.com/rsatyan/can-we-afford-another/raw/main/dist/can-we-afford-another.zip)
2. Add it to your Claude skills folder. ([Claude skills docs →](https://docs.claude.com/en/docs/claude-code/skills))
3. Restart Claude.

### Option B — clone the repo

```bash
git clone https://github.com/rsatyan/can-we-afford-another.git
```

Use `SKILL.md`, the `reference/` folder (research grounding), the `templates/` folder (output templates), and the `tools/` folder (HTML deliverables) directly.

### Invoke it

> *"Can my partner and I afford a second kid? We're in [metro], dual-income, locked our mortgage at 3% in 2021..."*

The skill conducts a 10-minute interview, gathers what it needs, and generates the five deliverables.

---

## The four scenarios

### I. Another Kid

Adding a second or third child. The most-asked-about scenario.

The 2026 wrinkle: cost of raising a young child is now $29,419/year, up 36% in two years. The pinch point most people don't see coming is *month 14* — when the second daycare bill, the car upgrade, and the emergency fund depletion all converge in the same week.

### II. Mom Moves In (parent care)

A parent moves in or becomes a major caregiving responsibility. The sandwich-generation scenario.

The 2026 wrinkle: paid in-home care is $77,792/year for full-time. Family caregivers spend 18.5 hrs/week on logistics. Lifetime cost is $250-400k in lost wages, retirement, and Social Security. Most people miss it because the cash flow technically works — but the retirement math silently doesn't, and the damage shows up in 2045.

### III. AI Layoff

A higher-earning spouse is cut, often in a 2026 AI-driven restructuring. Or: pre-positioning for the possibility.

The 2026 wrinkle: tech firms cut 73,200+ jobs in Q1 2026 alone, ~50% AI-attributed. Senior tech roles average ~6 months to find. Returning roles average -15% pay. **The layoff is a 3-year event, not a 6-month event** — the credit damage from months 4-9 affects the next mortgage refi, the next car loan, and insurance premiums for years.

### IV. Bigger House

Trading a sub-4% pandemic-rate mortgage for a 7% mortgage on a larger home.

The 2026 wrinkle: median home price $422k, mortgage rates ~7%. The differential is roughly $1,500/month forever. There is rarely a single lever that closes the math gap. The honest answer for most pandemic-rate holders is: stay and renovate. An $80k addition is almost always cheaper than a $250k trade-up.

---

## The four archetypes

Every analysis assigns the user one of four archetypes. Honest, not flattering.

| | Archetype | Tagline | Most common scenario |
|---|---|---|---|
| **I** | The Invisible Retirement Thief | *Your monthly budget works. Your 2045 retirement does not.* | Mom Moves In |
| **II** | The One-Emergency-Away Family | *You can handle this. You cannot handle this AND a transmission repair in the same quarter.* | Another Kid |
| **III** | The AI-Exposed Optimist | *Your career was the whole plan. Diversify it before you need to.* | AI Layoff |
| **IV** | The Upgrade Trap | *The dream house is what destroys the dream. Sometimes the best move is to stay.* | Bigger House |

The archetype goes on the Archetype Card. The card is designed to be screenshot. The screenshot is the share. The share is how this skill spreads.

---

## What's in the repo

```
can-we-afford-another/
├── SKILL.md                          # The core skill — interview, output sequencing, refusals
├── reference/
│   ├── scenarios.md                  # The four scenarios with research grounding
│   ├── archetypes.md                 # The four archetypes — names, taglines, traps, interventions
│   ├── data-sources.md               # Every number, source-graded (🟢 anchored / 🟡 estimate / 🔴 illustrative)
│   └── disclaimers.md                # Required disclaimer language and refusals
├── templates/
│   ├── verdict.md                    # Personalized verdict template
│   ├── this_week.md                  # 7-day action plan template
│   └── the_talk.md                   # Couples conversation pack template
├── tools/
│   ├── Decision_Simulator.html       # Interactive client-side simulator
│   └── Archetype_Card.html           # Magazine-cover-style identity card
├── examples/
│   └── sample-interactions.md        # Full worked examples across all four scenarios
├── docs/
│   └── LinkedIn_Post.md              # Three launch-post drafts in different registers
├── dist/
│   └── can-we-afford-another.zip     # Packaged skill (SKILL.md + reference/ + LICENSE)
├── wiki/                             # GitHub Wiki pages (upload to enable Wiki on repo)
│   ├── Home.md
│   ├── Getting-Started.md
│   ├── The-Four-Scenarios.md
│   ├── The-Archetypes.md
│   ├── Worked-Examples.md
│   ├── Research-Grounding.md
│   ├── FAQ.md
│   └── Privacy-and-Disclaimers.md
├── LICENSE                           # MIT
└── README.md                         # You are here
```

> **Wiki setup:** enable Wiki in your repo's Settings → Features, then clone the wiki repo (`<main-repo-url>.wiki.git`) and copy the files from `wiki/` into it. See "Publishing the Wiki" below.

---

## The research this is built on

The skill isn't vibes. It synthesizes published 2025-2026 data across five distinct streams:

- **Cost of raising children:** LendingTree 2025 Cost of Raising a Child report ($29,419/year, +36% in two years; 64% in debt; 77% exceeded expectations); Child Care Aware county-level daycare data; GOBankingRates February 2026.
- **Macro and tariff environment:** Yale Budget Lab (March 2026) — basket-weighted tariff impact; Tax Foundation; Joint Economic Committee 2026; Federal Reserve G.19 (April 2026) on credit card debt and APR.
- **Eldercare and sandwich generation:** CareScout (formerly Genworth) Cost of Care Survey 2025 ($35/hr median home aide; state-level breakdowns); AARP / National Alliance for Caregiving 2024; Thayer Partners February 2026.
- **AI and labor displacement:** Challenger Q1 2026 (73,200+ tech cuts); Anthropic CEO public statements; HBR January 2026; BLS / LinkedIn Workforce Report 2024-2025.
- **Housing, insurance, and savings:** NAR April 2026; Freddie Mac PMMS; Policygenius / LIMRA Insurance Barometer Study 2025; FDIC published rates April 2026; BLS National Compensation Survey 2024 (paid leave access ~27%); KFF analysis 2024-2025 (ACA vs. COBRA).

Every dollar figure is graded 🟢 (anchored), 🟡 (industry estimate), or 🔴 (illustrative). The full source list with citations is in [`reference/data-sources.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/data-sources.md).

---

## What this skill will *not* do

Non-negotiable refusals, enforced in the SKILL.md:

- Never tells you whether to have a child. Decision is yours; the skill answers "can you afford another," not "should you."
- Never recommends specific lenders, insurance carriers, brokerages, or financial products by name as endorsements.
- Never pretends to be a fiduciary. Always points to a fee-only fiduciary planner via [napfa.org](https://www.napfa.org/find-an-advisor).
- Never stores PII beyond the conversation. Names, addresses, account numbers given in-session are ephemeral.
- Won't run scenarios involving minors making financial decisions independently.
- Out of scope: divorce, estate planning, business formation, catastrophic medical events, lottery / windfall planning. Refers users to the right professional in each case.
- Won't help draft communication or analysis that exploits financial illiteracy, grief, or coerced consent.

---

## Honest limits

- This is decision-support, not financial advice.
- Five-year projections are directional, not predictive.
- Daycare and eldercare costs vary 50-100% by state and metro — adjust dollar figures to your actual region.
- FICO score impacts are approximate; FICO does not publish exact formulas.
- The skill names its source-grading inline so you know how much weight to put on each number.
- Tariff modeling uses Yale Budget Lab's basket assumptions; your spending mix differs.
- Rates and policies in 2026 are unusually volatile (mortgages, savings APYs, tariff policy, ACA subsidies). Verify before acting.

---

## Privacy

Everything you tell this skill stays in the conversation. No accounts. No database. No persistence. The Decision Simulator runs entirely in your browser — values entered there are never transmitted. The Archetype Card and Markdown deliverables are static once generated. When the conversation ends, your data is gone.

The skill imports Google Fonts in the HTML deliverables (display-only, no analytics). No tracking pixels, no third-party API calls, no telemetry. You can run the simulator in airplane mode.

---

## Publishing the Wiki

GitHub Wikis are stored as a separate repo. To enable yours:

1. Go to **Settings → Features** on the main repo, check **Wikis**.
2. Visit the Wiki tab and click "Create the first page" (just creates the wiki repo).
3. Locally:

   ```bash
   git clone https://github.com/rsatyan/can-we-afford-another.wiki.git
   cd can-we-afford-another.wiki
   cp ../can-we-afford-another/wiki/*.md .
   git add .
   git commit -m "Add wiki pages"
   git push
   ```

The eight pages from `wiki/` will populate the GitHub Wiki and link via `[[Page Name]]` syntax.

---

## Author

Built by **Satyan Avatara** ([@rsatyan](https://github.com/rsatyan)) at [Avatara Consulting](https://avataragpt.com). MIT-licensed. Use it, fork it, improve it.

If you ship a meaningful improvement, a PR is welcome. If you ship a version that helps people manipulate or harm others, we're not friends.

---

## Related work

- [`counterparty-mirror`](https://github.com/rsatyan/counterparty-mirror) — by the same author. Paste an email; Claude replies as the recipient would. Same philosophy: simulation over knowledge encoding.
- [`cheap-business-class-finder`](https://github.com/rsatyan/cheap-business-class-finder) — by the same author. Bundles flight-hacking strategies into a reusable agent. Where that one bundled *knowledge*, this one bundles a *decision pattern*.

All three are attempts to show what Claude skills can do when pointed at a specific, real, under-served problem.

---

## About

A 2026 financial decision simulator for parents. Not financial advice. Decision-support before talking to a fiduciary. Built because most "cost of raising a child" calculators on the internet give you a giant number with no path forward — and that's not what parents staring down 2026's hardest decisions actually need.

### Resources

- [Wiki](https://github.com/rsatyan/can-we-afford-another/wiki)
- [Decision Simulator](https://github.com/rsatyan/can-we-afford-another/blob/main/tools/Decision_Simulator.html)
- [SKILL.md](https://github.com/rsatyan/can-we-afford-another/blob/main/SKILL.md)
- [Sample Interactions](https://github.com/rsatyan/can-we-afford-another/blob/main/examples/sample-interactions.md)
- [Find a fee-only fiduciary planner →](https://www.napfa.org/find-an-advisor)

### License

MIT
