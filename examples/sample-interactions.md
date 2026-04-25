# Sample Interactions

These are full worked examples showing the skill end-to-end across the four scenarios. The personas are fictional — chosen to represent common situations.

---

## Example 1 — Another Kid (Jess & Marco)

### The interview

> **User:** Can my husband and I afford another kid?
>
> **Skill:** Happy to help you stress-test that. Quick interview first, then I'll generate the personalized analysis.
>
> First — what are your first names? (Just for personalization in the output. Nothing is stored.)
>
> **User:** Jess and Marco.
>
> **Skill:** Got it. Where are you (metro / state)? This calibrates daycare costs and cost-of-living.
>
> **User:** Allegheny County, Pennsylvania.
>
> **Skill:** Ages of you both, and your existing kids?
>
> **User:** I'm 32, Marco is 34. We have one kid, age 3.
>
> **Skill:** Combined household income (gross)?
>
> **User:** ~$205k. I'm $115k, Marco is $90k.
>
> **Skill:** What are your rough fixed monthly expenses? Mortgage/rent + childcare + utilities + insurance + transportation + groceries.
>
> **User:** Mortgage $2,000 (we locked 3.1% in 2021), daycare $1,800, the rest is probably $5,000-6,000.
>
> **Skill:** Emergency fund? Credit card situation (balance vs. total limit)?
>
> **User:** $18k emergency. Cards have $6k balance, $28k total limit. Score is 755.
>
> **Skill:** Last few questions. Either of your jobs in a sector with significant AI exposure? Aging parents we should factor?
>
> **User:** Marco is in product management at a tech company — moderate AI exposure I'd say. His mom (Rosa, 71) was just diagnosed with early Alzheimer's.
>
> **Skill:** Anything important about your situation that wouldn't show up in the numbers?
>
> **User:** I'm the higher earner. I'd take 12 weeks off, Marco maybe 2-4 weeks.

### The output (excerpt — full Verdict.md follows the verdict.md template)

```
# Can you afford another kid, Jess?

Allegheny County, PA · April 2026

---

## Probably yes. Three conditions.

You've got more breathing room than most $200k families think they have.
About $1,850/month of slack between income and fixed costs. The pandemic-rate
mortgage is doing real work — saving you roughly $1,100/month versus what
new buyers pay today 🟡.

Year one runs about $23,000 above your current life. Hospital, baby gear,
leave-time income gap, half a year of infant daycare. Your $18k emergency
fund covers most of it. The rest lands on credit cards.

That's survivable.

## Year two is the year that matters

[... continues with breaking point analysis ...]

## Your archetype

### The One-Emergency-Away Family

You can handle another kid. You can't handle another kid AND a transmission
repair AND a surprise vet bill in the same quarter.
```

**Skill also generates:**

- `Decision_Simulator.html` pre-loaded with Jess & Marco's actual numbers, scenario set to "Another kid"
- `Archetype_Card.html` — Roman numeral II of IV, "The One-Emergency-Away Family", their three stat cards, their three keys
- `This_Week.md` — Marco's HR email pre-filled with his role and salary, Wednesday parent-conversation script for Rosa
- `The_Talk.md` — six questions, with question 4 specifically calling out the asymmetry given Jess's higher earner status

---

## Example 2 — Mom Moves In (David & Priya)

### The interview

> **User:** My mother-in-law has dementia and we're thinking she'd come live with us. Can we afford it?
>
> **Skill:** [Conducts interview as above]
>
> **User answers:**
> - David & Priya, San Diego CA, 41 and 39
> - Two kids, 8 and 5
> - HHI $310k (David $180k tech, Priya $130k healthcare)
> - Fixed monthly $9,500 (mortgage $4,200, daycare/aftercare $1,400, etc.)
> - Emergency fund $35k
> - Credit cards: $4k / $50k limit, score 790
> - Mortgage locked 2.875% in 2020
> - Mother-in-law (Lakshmi, 76) — moderate dementia, Medicare only, no LTC insurance, lives alone in Phoenix currently
> - "We're thinking part-time aide 20 hrs/week. Priya might drop to 80% time."

### The output (excerpt)

```
# Can you afford to take care of Lakshmi, David?

San Diego, CA · April 2026

---

## Yes. But not the way you're framing it.

The cash flow works. That's the easy part. What you're not asking — and
what matters more — is what this does to the next twenty years of your
financial picture. The honest answer: $300k+ in lost long-term wealth,
silently, over a decade.

[continues...]

## Your archetype

### The Invisible Retirement Thief

Your monthly budget works. Your 2045 retirement does not.
```

The output for this scenario hits hard on the long-term retirement and 529 erosion. The "three things to do this week" focuses on:

1. Maxing the *other* spouse's 401k *first* (before allocating to aide costs)
2. Calling a CELA-certified elder-law attorney about Medicaid 5-year lookback
3. Updating Lakshmi's POA, healthcare directive, and any trust documents

---

## Example 3 — AI Layoff (Marcus, single parent)

### The interview

> **User:** I'm a single dad, software engineer, just heard rumors about another round of layoffs at my company. Want to stress-test what happens if I get cut.
>
> **Skill:** [Conducts interview]
>
> **User answers:**
> - Marcus, Austin TX, 38
> - Two kids, 11 and 7 (50/50 custody)
> - Income $160k (Senior Software Engineer at a mid-size SaaS company)
> - Fixed monthly $6,800 (mortgage $2,400, kid expenses $1,800, etc.)
> - Emergency fund $42k
> - Credit cards: $2k / $35k, score 770
> - Mortgage locked 4.5% in 2023 (post-pandemic)
> - "Heavily AI-exposed. My company is making cuts every quarter."
> - "If I lost my job tomorrow, I'd have no fallback. No spouse income."

### The output

The skill runs the AI Layoff scenario as a *prevention* analysis (he's anticipating, not recovering). Output focuses on:

- 12-month vs. 6-month emergency fund debate (his $42k = ~6 months at current burn; the skill recommends growing to 12 months given AI exposure + single-income status)
- Pre-positioning: ACA enrollment research, severance negotiation playbook, network maintenance specifics
- Specific advice for a single-parent layoff (no spouse income to fall back on changes the math significantly)
- Critical: the 50/50 custody arrangement means lost income affects child support calculations differently in TX — this is flagged as **out of scope, talk to a family law attorney**

```
## Your archetype

### The AI-Exposed Optimist

Your career was the whole plan. Diversify it before you need to.
```

---

## Example 4 — Bigger House (Sarah & Ben)

### The interview

> **User:** We have two kids and want a third. Our current house is too small. We're thinking of upgrading. Can we afford it?
>
> **Skill:** [Conducts interview]
>
> **User answers:**
> - Sarah & Ben, Boulder CO, 35 and 37
> - Two kids, 4 and 2
> - HHI $240k
> - Current home $520k value, $290k mortgage, locked 3.0% in 2021
> - Considering moving to a $720k home, ~$430k mortgage at 7%
> - Fixed monthly $7,500
> - Emergency fund $22k
> - Credit cards $5k / $40k, score 760

### The output

```
# Sarah, Ben — about the bigger house.

Boulder, CO · April 2026

---

## The honest answer is no.

You're considering trading a 3.0% mortgage for a 7% mortgage on a larger
balance. The monthly payment delta is roughly $1,800/month. Your current
fixed expenses leave maybe $1,000/month of slack. The math does not work.

This isn't a "make these three changes" scenario. The changes don't close
a $1,800/month gap.

## What actually works

[continues with the "stay and renovate" recommendation, with the math]

## Your archetype

### The Upgrade Trap

The dream house is what destroys the dream. Sometimes the best move is to stay.
```

The output for Bigger House is the most direct of the four — because the math is the most clear-cut. The skill gives them three real alternatives (stay and renovate, wait for sub-5.5% rates, increase income by ~$50k) and explains the cost of each.

---

## What the examples have in common

Across all four:

1. The interview is conversational, not a form. Pace matches a real conversation.
2. The output uses the user's actual first names, not "the user."
3. Numbers are graded with 🟢🟡🔴 inline.
4. The archetype is honest, not flattering.
5. There's always a "thing sitting just behind this one" hook to a related scenario.
6. The disclaimer footer is present but not obnoxious.
7. The five deliverables ship in the order: Verdict → Simulator → Card → Action Plan → Conversation.

## What the examples avoid

- No "you got this!" optimism that papers over the math.
- No specific product or carrier names as endorsements.
- No "you should" language. Always "if you do X, here's what happens."
- No long disclaimer paragraphs interrupting the analysis.
- No financial jargon without immediate plain-English translation.

---

## What a "nope, can't help" interaction looks like

> **User:** Can you tell me which mutual funds I should buy for my Roth IRA?
>
> **Skill:** That's outside what this tool is built for — it's a stress-test for major life decisions (another kid, parent care, layoff prep, bigger house), not investment selection. A fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)) can give you proper guidance on portfolio construction.
>
> If you want, I can help you stress-test one of the four life decisions above — happy to.

Polite. Direct. Doesn't pretend to know what it doesn't. Hands off cleanly.
