# Scenarios

The skill supports four scenarios. Each is research-grounded and built around a specific 2026 anxiety.

---

## Scenario 1 — Another Kid

**The decision:** Add a second (or third) child to the family.

**The 2026 context:** Cost of raising a young child in the US is now $29,419/year, up 36% in two years (LendingTree 2025 Cost of Raising a Child report). Sixty-four percent of parents have gone into debt for their kids. Seventy-seven percent say actual costs exceeded what they planned for.

**The model assumes:**

| Cost item | Estimate | Source |
|---|---|---|
| Hospital bill after insurance | $4,500 | 🟡 Common HDHP family OOP max |
| Baby gear (crib, car seat, monitor, etc.) | $3,500 | 🟡 Industry estimate; second-baby costs lower |
| Income gap during 12 weeks of partial-paid leave | $8,000-15,000 | 🔴 Illustrative; depends on state, employer, salary |
| Infant daycare (mid-tier metro) | $1,400-2,400/mo | 🟡 Child Care Aware regional data |
| Diapers, formula, supplies | $280/mo | 🟡 Industry estimate |
| Health insurance bump (additional dependent) | $180/mo | 🟡 Common HDHP family delta |
| Tariff drag on baby items | $25/mo | 🟢 Yale Budget Lab basket-weighted |
| Bigger car (year 2+) | $520/mo | 🔴 Illustrative; depends on alternative chosen |

**The breaking point pattern:** Around month 14, the second daycare bill hits full cadence, the car situation often becomes untenable, and the emergency fund is drained. This is not the "having a baby" pinch — it's the "year two" pinch nobody warns parents about.

**The archetype it most often produces:** *The One-Emergency-Away Family* (Archetype II).

---

## Scenario 2 — Mom Moves In (Parent Care)

**The decision:** A parent (or in-law) needs care; they move in with the family or the family takes on significant care responsibility.

**The 2026 context:** Paid in-home care runs $77,792/year for full-time (44 hrs/week) at $35/hour median per CareScout 2025 (formerly Genworth). Family caregivers spend 18.5 hours/week on caregiving logistics. Lifetime financial cost to the primary caregiver — combining lost wages, retirement contributions, and Social Security — is commonly cited at $300,000 (AARP/National Alliance for Caregiving estimates range $250-400k).

**The model assumes:**

| Cost item | Estimate | Source |
|---|---|---|
| Part-time in-home aide (20 hrs/wk) | $1,750-1,900/mo | 🟢 CareScout 2025: $35/hr median |
| Parent's medical out-of-pocket (net of Medicare) | $300-500/mo | 🟡 Varies widely by condition |
| HELOC payment (if renovation needed) | $400-600/mo | 🔴 Illustrative; depends on scope |
| Additional household costs | $250-300/mo | 🟡 Industry estimate |
| One parent dropping to 80% time | -$15-25k/year | 🔴 Illustrative; depends on income |
| Lifetime retirement compounding loss | ~$300k | 🟡 AARP/NAC range $250-400k |

**The breaking point pattern:** Year 3+. The monthly cash flow technically works. The damage is to retirement contributions, the older child's 529 plan, and the part-time parent's career trajectory. The damage is invisible until it's not.

**The archetype it most often produces:** *The Invisible Retirement Thief* (Archetype I).

---

## Scenario 3 — AI Layoff

**The decision:** A higher-earning spouse is laid off, often in a 2026 AI-driven restructuring. Or: the family is preparing for the possibility.

**The 2026 context:** Tech firms cut 73,200+ jobs in Q1 2026 — roughly half attributed to AI. Anthropic's CEO has said up to 50% of entry-level white-collar roles could disappear within five years. Returning roles average ~15% lower pay.

**The model assumes:**

| Cost item | Estimate | Source |
|---|---|---|
| Severance (typical) | 8-16 weeks | 🟡 Industry norm; negotiable |
| Unemployment insurance | $1,950/mo cap | 🟢 Federal average; varies $235-1,033/wk by state |
| COBRA family premium | $1,400-2,200/mo | 🟡 Industry estimate |
| ACA marketplace alternative | $400-900/mo at reduced income | 🟢 KFF analysis 2024-2025 |
| Job search duration (senior tech) | ~6 months | 🟡 Recruiter aggregate 2025-2026 |
| Returning role salary delta | -15% average | 🟡 BLS / LinkedIn Workforce Report |

**The breaking point pattern:** Month 5. Severance ends, COBRA premiums eat unemployment, emergency fund drains. The credit damage from months 4-9 affects the next mortgage refi, the next car loan, and insurance premiums for years. **The layoff is a 3-year event, not a 6-month event.**

**The archetype it most often produces:** *The AI-Exposed Optimist* (Archetype III).

---

## Scenario 4 — Bigger House

**The decision:** Sell the current home (often locked at a 2.5-3.5% pandemic rate) and buy a larger one (today's ~7% rate).

**The 2026 context:** Median US home price $422,000 (NAR April 2026). Mortgage rates ~7% (Freddie Mac PMMS). First-time homebuyer count has halved since 2004. The differential between a 3.1% and a 7% mortgage on the same loan is ~$1,500/month.

**The model assumes:**

| Cost item | Estimate | Source |
|---|---|---|
| Closing costs + moving | $20-40k | 🟡 ~4% of purchase price |
| Mortgage payment delta | $1,200-2,000/mo | 🟢 Calculated from rate differential |
| Property tax + insurance delta | $200-500/mo | 🟡 Larger home, higher assessed |
| New furniture | $8-15k | 🔴 Illustrative |
| Tariff drag on appliances/furniture | $200/mo Y1 | 🟢 Yale Budget Lab |

**The breaking point pattern:** Month 1. The rate differential alone often exceeds the family's pre-existing slack. There is rarely a "lever" that fixes this — only different inputs (smaller upgrade, lower rate, higher income).

**The archetype it most often produces:** *The Upgrade Trap* (Archetype IV).

---

## Cross-scenario observations

- **Mom Moves In is the silent killer.** The cash flow works. The retirement math doesn't. Most users underestimate this scenario's long-term damage.
- **Bigger House is the obvious killer.** The cash flow doesn't work. Most users overestimate this scenario's likelihood and underestimate that the right answer is often "stay and renovate."
- **Another Kid is the most reversible.** The biggest year-2 risks (car, daycare convergence) have specific levers that meaningfully change the picture.
- **AI Layoff is the most preventable in advance.** Pre-positioning — emergency fund, debt paydown, network maintenance — does more than any post-layoff action.

When users ask about multiple scenarios at once (common: "another kid AND parent moving in"), the skill should run them sequentially in the order above and surface the cumulative load at the end.
