# Research Grounding

Every dollar figure in the skill traces back to a published source. This page summarizes the research foundation. Full source list with citations is in [`reference/data-sources.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/data-sources.md).

---

## Source-grading legend

Numbers are tagged with one of three confidence levels:

| Tag | What it means |
|---|---|
| 🟢 **Anchored** | Drawn from a published, citable source (government, industry association, peer-reviewed research, major data provider). |
| 🟡 **Industry estimate** | Reasonable approximation; varies 20-40% by region, vendor, or individual circumstance. |
| 🔴 **Illustrative** | Used to demonstrate a mechanism or relationship. Should not be treated as a forecast for any specific person. |

You'll see these tags inline throughout `Verdict.md`, the simulator's tooltip text, and the action plan.

---

## The five literature streams

### 1. Cost of raising children

- **LendingTree 2025 Cost of Raising a Child report** ($29,419/year, +36% in two years)
- **LendingTree 2025 Parent Cost Survey** (64% of parents in debt for kids; 77% say costs exceeded expectations)
- **GOBankingRates February 2026** (birth + first year cost ranges)
- **Child Care Aware of America** (county-level daycare cost data)

### 2. Tariff and macro environment

- **Yale Budget Lab** (March 2026) — basket-weighted tariff impact estimates
- **Tax Foundation** (March 2026) — alternative tariff methodology
- **Joint Economic Committee** (2026) — congressional tariff projections
- **Federal Reserve G.19** (April 2026) — credit card debt, APR, delinquency

### 3. Eldercare and sandwich generation

- **CareScout (formerly Genworth) Cost of Care Survey 2025** ($35/hr median home aide; state-level breakdowns)
- **AARP / National Alliance for Caregiving 2024** (caregiving hours, lifetime cost estimates)
- **Thayer Partners February 2026** ($150-200k eldercare; $300k lost lifetime wages)
- **U.S. News & World Report April 2026** (in-home care cost guide)

### 4. AI and labor displacement

- **Challenger Q1 2026** (73,200+ tech job cuts; 50% AI-attributed)
- **Anthropic CEO public statements** (entry-level white-collar exposure)
- **HBR January 2026** (white-collar AI exposure analysis)
- **BLS / LinkedIn Workforce Report 2024-2025** (returning role salary delta)

### 5. Housing, insurance, and savings

- **National Association of Realtors April 2026** (median home price, first-time buyer data)
- **Freddie Mac PMMS** (mortgage rates)
- **CFPB analysis** (credit score → mortgage rate sensitivity)
- **Policygenius / LIMRA Insurance Barometer Study 2025** (term life pricing)
- **FDIC published rates April 2026** (savings APY, national averages)
- **BLS National Compensation Survey 2024** (paid leave access ~27%)
- **KFF analysis 2024-2025** (ACA vs. COBRA cost comparison)

---

## Numbers we deliberately *don't* model

The skill is silent on the following, and outputs explicitly say so when relevant:

- **Investment returns and asset growth.** Five-year retirement projections require return assumptions the skill does not make.
- **Tax optimization.** Federal/state/local tax interactions require a CPA.
- **Estate planning.** Trust structures, beneficiary designations, probate.
- **Insurance gap analysis.** Whether your specific coverage is adequate.
- **Stock vesting, ESPP, deferred compensation.** Highly individual.
- **Legal events.** Divorce, business sale, lawsuit.

A real financial plan needs all of this. The skill is a *first-pass stress test* before that real plan happens.

---

## Why source-grading matters

Most "cost of raising a child" calculators online treat their numbers as authoritative. They are not. Real-world variation is enormous — daycare alone ranges from $900/month rural to $3,500/month NYC. Telling a parent in rural Pennsylvania the "average" daycare cost is $1,800 is technically true and practically useless.

The skill's source-grading is a way of being honest about what we know vs. what we're estimating. The 🟢 numbers you can roughly trust. The 🟡 numbers are starting points. The 🔴 numbers are for demonstrating mechanisms — replace them with your actual numbers when you do the real planning conversation.

---

## When the data goes stale

Numbers were verified as of **April 2026**. The following will change:

- **Mortgage rates** — change daily
- **Savings APYs** — change monthly
- **Tariff policy** — actively changing
- **Tax law** — multiple changes pending
- **Insurance premiums** — annual repricing
- **Eldercare costs** — annual CareScout updates
- **Federal benefits** — Social Security, Medicare, ACA subsidies subject to legislative changes

If reading this more than 12 months after April 2026, treat all figures as historical reference and re-pull current numbers. The structural insights (the four scenarios, the four archetypes, the asymmetry framings) age better than the dollar amounts.

---

## Honest limits of the analysis

State these openly when relevant:

- Five-year projections are directional, not predictive.
- The model assumes inflation continues roughly in line with 2025-2026 averages.
- Tariff modeling uses Yale Budget Lab's basket assumptions; your actual mix differs.
- FICO score impacts are approximate; FICO does not publish formulas.
- Eldercare costs vary 50-100% by state.
- ACA subsidy availability is income-dependent.

---

## Next: [[Privacy and Disclaimers]]
