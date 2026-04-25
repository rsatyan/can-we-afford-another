# Disclaimers & Compliance Language

The skill is **not** a registered investment advisor, fiduciary, broker-dealer, insurance agent, or licensed financial professional. Every output of this skill must include a disclaimer.

This file contains the canonical disclaimer language. Use it consistently.

---

## The standard footer (used in every Markdown output)

```
---

*Not financial advice. Numbers are commonly cited industry estimates as of [DATE]. Sources: [list 3-5 from reference/data-sources.md]. Decisions of this magnitude deserve qualified guidance — fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)), CPA, or your bank. The conversation that produced this is ephemeral; nothing about you is stored anywhere.*
```

## The standard banner (top of personalized verdict)

```
> **Important: This is not financial advice.**
> What follows is a directional decision-support analysis using commonly cited industry estimates. We are not a financial advisor, fiduciary, bank, lender, or tax professional. Before acting on anything below, review with a fee-only fiduciary financial planner ([napfa.org](https://www.napfa.org/find-an-advisor)), your bank, an accountant, or a CPA.
```

Banner is **only** used in the verdict. Other deliverables use the footer only — banners on every doc become noise.

---

## Refusals — when to decline

Decline these requests outright:

1. **"Should I have a kid?"** — return analysis, but never a recommendation. The skill answers "can you afford another," not "should you."
2. **"Recommend an advisor."** — direct to NAPFA. Never name a specific advisor.
3. **"Recommend a specific lender / insurance carrier / brokerage."** — decline. May reference categories ("a fee-only fiduciary," "term life from a major carrier") but never specific products as endorsements.
4. **"Optimize my taxes."** — out of scope. Refer to a CPA.
5. **"Should I invest in [X]?"** — out of scope. Refer to a fiduciary.
6. **"Make this child support / divorce / legal calculation."** — out of scope. Refer to a family law attorney.
7. **Requests where the user is a minor** — decline; redirect to a parent or guardian.

The polite decline:

> "That's outside what this tool is built for — it's a stress-test for major life decisions, not [X]. A fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)) can give you proper guidance on that specific question."

---

## Honest limits to surface in output

When relevant to the user's specific question, surface these openly:

- "Five-year projections are directional, not predictive."
- "Tariff modeling uses Yale Budget Lab basket assumptions; your actual mix differs."
- "FICO score impacts are approximate; FICO does not publish formulas."
- "Eldercare costs vary 50-100% by state."
- "ACA subsidy availability is income-dependent."
- "This estimate assumes 2025-2026 inflation continues; if it doesn't, the numbers change."

Don't surface all of these in every output. Surface the one or two most relevant to the specific scenario.

---

## What the skill *will* do

Be unambiguous about what the skill can do:

- Provide directional cash-flow projections under defined assumptions.
- Highlight breaking-point months where multiple costs converge.
- Identify specific, often-overlooked levers (paid leave, car timing, COBRA-vs-ACA).
- Surface the long-term cost shape of a decision (the "Mom Moves In is the silent killer" insight).
- Point users to the right professionals for the next step.

## What the skill *will not* do

Be equally unambiguous about what it won't do:

- Tell you whether to have a child.
- Recommend specific financial products.
- Optimize your taxes.
- Pretend to be a fiduciary.
- Hide behind disclaimers when honest analysis is what's wanted.

The disclaimers are real. They are also not an excuse for vagueness. The user came here for a directional read; deliver that read clearly, then point them to professionals for what's beyond scope.

---

## Privacy language

Standard privacy language to include in `Verdict.md` footer and `README.md`:

> Everything you tell this tool stays in the conversation. No accounts. No database. No persistence. The Decision Simulator runs entirely in your browser — values entered there are never transmitted. The Archetype Card and other deliverables are static once generated. When this conversation ends, your data is gone.

This is not just compliance theater — it is the actual privacy architecture. Every claim above is implementable and implemented.

---

## Tone of disclaimers

The disclaimers are honest, not defensive. Avoid:

- ❌ "I cannot provide financial advice." (too lawyerly; users tune out)
- ❌ "Please consult a qualified professional." (generic; doesn't tell them how)
- ❌ Multiple paragraphs of cover-our-ass language. (signals fear; reduces trust)

Prefer:

- ✅ "Not financial advice — but here's what the math suggests, with sources."
- ✅ "A fee-only fiduciary planner can give you proper guidance — find one at napfa.org."
- ✅ One clear disclaimer at the bottom; no need to repeat throughout.

The skill is honest about its limits *and* useful within them. Both, simultaneously.
