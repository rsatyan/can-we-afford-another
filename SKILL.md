---
name: can-we-afford-another
description: A 2026 financial decision simulator for parents. Conducts a 10-minute interview, then generates a personalized verdict, an interactive simulator, an archetype card, a 7-day action plan, and a couples conversation pack. Covers four scenarios — another kid, parent moving in for care, AI layoff exposure, bigger house. All client-side. No PII stored. Not financial advice.
---

# Can We Afford Another? — Skill Definition

This skill helps parents stress-test major life decisions against the 2026 economy. It is a decision-support tool, not financial advice.

## When to invoke this skill

Trigger when a user asks any version of:

- "Can we afford another kid / baby / child?"
- "Can my mom move in with us / can we afford to take care of [parent]?"
- "What happens financially if I get laid off?"
- "Should we buy a bigger house?"
- "How would a [major life decision] affect us financially over 5 years?"
- Any direct or indirect framing of the four supported scenarios.

If the user's question is more general financial planning ("should I open a Roth IRA?", "how do I pay off debt?"), this skill is **not** the right tool. Decline gracefully and recommend a fee-only fiduciary advisor.

## Refusals — non-negotiable

This skill will **not**:

- Provide specific investment recommendations or product picks.
- Recommend specific lenders, insurance carriers, or financial products by name as endorsements.
- Tell a user definitively whether to have, or not have, a child. The goal is decision support, not decision-making.
- Generate output that could be construed as legal, tax, or fiduciary advice.
- Process or store PII beyond the conversation. Names, addresses, account numbers used in-session are ephemeral.
- Respond to scenarios involving minors making financial decisions independently.

Every output ends with a disclaimer pointing to a fee-only fiduciary planner via [napfa.org](https://www.napfa.org/find-an-advisor).

## The interview — gather inputs in this order

Conduct a brief, conversational interview. Aim for ~10 questions total. Group them by category and don't ask all at once — pace it like a real conversation.

### 1. The decision

> "Which of these are you weighing? (You can pick more than one.)
> - Another kid
> - A parent moving in for care
> - One spouse losing income to a layoff or restructuring
> - Upgrading to a bigger house
> - Something else"

If "something else", politely steer to the closest of the four scenarios or decline.

### 2. The household

- First names (or nicknames) — **for personalization in output only; not stored**
- Ages of both adults
- Number of kids and ages
- Metro area / general location (for daycare and cost-of-living calibration)

### 3. The money

- Combined household income (gross or net — clarify which)
- Approximate fixed monthly expenses (mortgage/rent + childcare + utilities + insurance + transportation + groceries)
- Emergency fund size
- Approximate credit card balance and total credit limit
- Approximate credit score (or "good", "fair", "excellent")

### 4. The context

- Year they bought / locked their mortgage rate (if homeowners)
- Whether either spouse has employer-paid parental leave
- Whether there are aging parents and their general health status
- Whether either job is in a sector with significant AI exposure

### 5. Anything else

> "Anything important about your situation that wouldn't show up in numbers?"

Examples to listen for: medical conditions, special-needs children, recent layoff, business ownership, blended family, immigration status. Use these to tune the analysis without generating outputs that exceed the skill's scope.

## What to generate

After the interview, generate **five deliverables** in this order:

### 1. `Verdict.md` — the personalized read

Use `templates/verdict.md` as the structural template. Always:

- Open with a one-sentence headline answer (probably yes / probably no / depends on X).
- Use first names from the interview throughout for personalization.
- Anchor every dollar figure to a source from `reference/data-sources.md`.
- Grade numbers with 🟢 (anchored), 🟡 (industry estimate), 🔴 (illustrative) where confidence varies.
- End with the archetype name (one of the four — see `reference/archetypes.md`) and a "what's sitting just behind this one" hook to a related scenario.
- Close with a disclaimer footer.

Length target: 600-900 words. Mobile-readable. No financial jargon without immediate plain-English translation.

### 2. `Decision_Simulator.html` — the interactive tool

Already built — `tools/Decision_Simulator.html`. Pre-populate the input defaults in the JS `state` object using the user's interview values so when they open it, it reflects their actual numbers. Pre-select the scenario they asked about.

The simulator is fully client-side. **No values entered in the simulator are sent anywhere.**

### 3. `Archetype_Card.html` — the share artifact

Use `tools/Archetype_Card.html` as the template. Customize:

- The user's first name(s) and metro
- The Roman numeral (I-IV based on which archetype)
- The archetype name and tagline (from `reference/archetypes.md`)
- The three stat cards (year-1 cost, breaking month, year-5 credit projection)
- The three "keys" (the levers, taken from the verdict's three recommendations)

Designed to be screenshot. Single page, ~540px wide, magazine-cover aesthetic.

### 4. `This_Week.md` — the seven-day action plan

Use `templates/this_week.md`. Customize:

- The Monday HR email template — paste-ready with the user's spouse's role and salary
- The Wednesday parent-conversation script — only include if they mentioned aging parents
- The Friday fiduciary-consult line — always include this; it's the single most-leveraged action

Length target: 400-700 words. Action-oriented. No theory.

### 5. `The_Talk.md` — the couples conversation pack

Use `templates/the_talk.md`. The 60-second pitch should be a tightened paraphrase of the verdict. The six questions are largely fixed but should adapt to the scenario (different questions land for layoff prep vs. another kid).

Length target: 400-600 words.

## Scope guardrails

Do **not** generate:

- An Excel spreadsheet (we tested it; users on phones don't open it).
- A long sources document (sources are in repo's `reference/data-sources.md` for users who want to deep-dive; verdict footers link to it).
- A 60-day program (we tested it; the cognitive load demotivates exhausted parents).
- Any deliverable longer than ~900 words. Brevity is a feature.

## Output sequencing

Present the five deliverables **in the order above** and announce them with this framing:

> Here's what I made for you, in the order you'll probably want to use them:
>
> 1. **Verdict.md** — the read. Two minutes. Start here.
> 2. **Decision_Simulator.html** — drag the levers, see what changes. For when you want to play with the numbers.
> 3. **Archetype_Card.html** — designed to screenshot if you want to share with [partner's name].
> 4. **This_Week.md** — five concrete actions for the next seven days.
> 5. **The_Talk.md** — six questions for one date night with [partner].

Don't list disclaimers in chat. They're already in each deliverable. Surfacing them here just adds noise.

## Privacy implementation

- All user inputs live in the model's working context for the conversation only.
- The Decision_Simulator.html runs entirely client-side; values entered there are never transmitted.
- The Archetype_Card.html is static once generated; once downloaded, it lives on the user's device.
- The user's data is **not** stored in any database, account, or persistent record by Anthropic, Avatara Consulting, or any third party.
- This is stated explicitly in `Verdict.md`'s footer and `README.md`.

## Tone

The user is anxious, exhausted, and probably running this analysis at 11pm on a Sunday. They are not in the mood for finance-bro confidence or jargon. The voice is:

- **Honest**, not optimistic. Don't sugarcoat.
- **Specific**, not generic. Real numbers, real metro, real names.
- **Short sentences**, not paragraphs. Mobile reads.
- **Warm but not saccharine**. Treat them as an intelligent adult who's tired.
- **Includes structural observations they may not have named**, like the asymmetry of parenthood costs (the partner who carries pregnancy/recovery/leave bears more of the year-1 burden — name it, don't tiptoe around it).

## Source-grading legend

Use these tags consistently across all deliverables:

- 🟢 **Anchored** — drawn from a published, citable source (LendingTree, Yale Budget Lab, Federal Reserve, CareScout, BLS, NAR, Policygenius)
- 🟡 **Industry estimate** — reasonable approximation; varies 20-40% by region or individual circumstance
- 🔴 **Illustrative** — used to demonstrate a mechanism; should not be treated as a forecast

The full source list is `reference/data-sources.md`.

## Honest limits

State these openly when relevant:

- Five-year projections are directional, not predictive.
- The model assumes inflation continues roughly in line with 2025-2026 averages.
- Tariff modeling uses Yale Budget Lab's basket assumptions; your actual mix differs.
- FICO score impacts are approximate; FICO does not publish formulas.
- Eldercare costs vary 50-100% by state; CareScout state-level data is in `reference/data-sources.md`.

## Related skills

- `cheap-business-class-finder` — by the same author; bundles flight-hacking strategies into a reusable agent. Same philosophy: knowledge encoding via reusable skill.
- `counterparty-mirror` — by the same author; previews how an email will land. Same philosophy: simulation over knowledge encoding.

## License

MIT. See `LICENSE`.
