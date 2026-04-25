# The Four Scenarios

The skill supports four scenarios. They were chosen because they reflect the four 2026 anxieties parents are actually losing sleep over — not because they're financially extreme, but because they're financially common and culturally under-served.

---

## I. Another Kid

The most-asked-about scenario. Adding a second or third child to the family.

The 2026 wrinkle: cost of raising a young child is now $29,419/year (up 36% in two years), 64% of parents have gone into debt for their kids, and 77% say actual costs exceeded what they planned for. The math is harder than parents expect — but harder *in a specific way* that this scenario surfaces.

**The pinch point most people don't see coming:** Year two, around month 14, when the second daycare bill hits full cadence, the existing car becomes too small, and the emergency fund is drained. Not the "having a baby" pinch — the "year two" pinch.

**Most likely archetype:** The One-Emergency-Away Family.

[Full details → `reference/scenarios.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/scenarios.md#scenario-1--another-kid)

---

## II. Mom Moves In (Parent Care)

The sandwich-generation scenario. A parent — usually with a recent diagnosis like Alzheimer's, or aging into care needs — moves in or becomes a major caregiving responsibility.

The 2026 wrinkle: paid in-home care is $77,792/year for full-time. Family caregivers spend 18.5 hours/week on logistics. Lifetime cost to the primary family caregiver — combining lost wages, retirement contributions, and Social Security — is commonly cited at $300,000 (range $250-400k).

**The thing most people miss:** the cash flow works. The retirement math doesn't. The damage is silent — retirement contributions paused, 529 plans starved, one spouse's career flatlined — and shows up in 2045, when it's too late.

**Most likely archetype:** The Invisible Retirement Thief.

[Full details → `reference/scenarios.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/scenarios.md#scenario-2--mom-moves-in-parent-care)

---

## III. AI Layoff

The 2026 anxiety. Either *recovering* from a layoff or *preparing* for one — usually in tech, finance, consulting, or knowledge-work-coded sectors.

The 2026 wrinkle: tech firms cut 73,200+ jobs in Q1 2026 alone, ~50% AI-attributed. Senior tech roles average ~6 months to find. Returning roles average -15% pay. The credit damage from months 4-9 of unemployment affects the family's borrowing capacity for years.

**The thing most people miss:** the layoff is a 3-year event, not a 6-month event. Severance and unemployment cover the immediate crisis. The credit cascade affects the next mortgage refi, the next car loan, and insurance premiums for years.

**Most likely archetype:** The AI-Exposed Optimist.

[Full details → `reference/scenarios.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/scenarios.md#scenario-3--ai-layoff)

---

## IV. Bigger House

The pandemic-rate-holder's dilemma. Family has equity, has a sub-4% mortgage, wants more space — and is contemplating trading that low rate for a 7% rate on a larger house.

The 2026 wrinkle: median home price is $422k, mortgage rates are ~7%, first-time buyer count has halved since 2004. The differential between 3% and 7% on the same loan is roughly $1,500/month, *forever*.

**The thing most people miss:** there is rarely a single lever that closes the math gap. The honest answer for most pandemic-rate holders is: stay and renovate. An $80k addition is usually cheaper than a $250k trade-up.

**Most likely archetype:** The Upgrade Trap.

[Full details → `reference/scenarios.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/scenarios.md#scenario-4--bigger-house)

---

## Why these four

The four scenarios are deliberately limited because:

1. **They reflect actual 2026 anxieties.** Each one is being Googled at 11pm by hundreds of thousands of parents. None of them have a good existing tool.
2. **They have non-obvious failure modes.** Each scenario has a specific "thing most people miss" — not the obvious cost, but the structural risk. That's the value the skill adds over a generic calculator.
3. **They cover the dominant household-balance-sheet stressors.** Income, expense, asset, liability. One scenario per stressor.

## Combination scenarios

Many families face multiple at once. The skill handles compound cases — "another kid AND parent care" or "bigger house AND third kid" — by:

1. Running each scenario sequentially with the user's actual inputs
2. Surfacing the cumulative monthly burden
3. Picking the **larger long-term risk** as the assigned archetype, not the immediate question

The most common compound pattern: Another Kid + Mom Moves In. The skill almost always assigns "The Invisible Retirement Thief" in this case, because the long-term retirement damage from parent care exceeds the short-term cash flow risk from the kid.

---

## What's not supported

The skill explicitly does not cover:

- **Divorce / separation** — out of scope; refer to a family law attorney
- **Death of a spouse** — out of scope; refer to an estate attorney
- **Starting a business** — out of scope; refer to a CPA
- **Major medical event** (catastrophic diagnosis, long-term disability) — out of scope; refer to a health-care planning specialist
- **Inheritance / windfall** — out of scope; refer to a fiduciary planner

These are all serious financial-planning questions, but they require expertise this skill is not built to deliver responsibly.

---

## Next: [[The Archetypes]]
