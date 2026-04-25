# FAQ

Common questions and edge cases.

---

## Privacy and data

### Does the skill store my financial data?

No. Everything you tell the skill stays in the conversation context for the length of the chat and is discarded when the chat ends. The Decision Simulator runs entirely in your browser — values entered there are never transmitted. The Archetype Card and other deliverables are static once generated. When this conversation ends, your data is gone.

### Does Anthropic see my numbers?

The conversation goes through Claude (Anthropic's model). Anthropic's standard Claude.ai data retention policies apply. Anthropic does not train on this conversation if you're using their consumer product with default settings. Verify with [Anthropic's privacy policy](https://www.anthropic.com/privacy) for current terms.

### What about the Decision Simulator? Where does that data go?

The simulator runs *entirely in your browser*. JavaScript executes locally. No fetch calls, no API endpoints, no analytics, no tracking pixels. Open it in airplane mode if you want — it works.

### Can I use this anonymously?

Yes. The skill never asks for or stores PII beyond first names (used for personalization in the output, discarded after). You can use a fake first name, give approximate income ranges, and get a useful analysis.

---

## Scope

### Can the skill tell me whether to have a child?

No. It can tell you what the math looks like under various scenarios. The decision is yours.

### Can the skill recommend specific investments / lenders / insurance carriers?

No. It will name *categories* — "a fee-only fiduciary planner," "term life from a major carrier," "ACA-marketplace plan" — but never specific products as endorsements.

### Is this financial advice?

No. It's decision-support. A starting point for a real conversation with a fee-only fiduciary planner ([napfa.org](https://www.napfa.org/find-an-advisor)).

### What if my situation doesn't fit any of the four scenarios?

The skill will tell you so politely and decline. Most major family financial decisions map to one of the four — but not all. If yours doesn't, a fiduciary planner is the right next step.

### Can I run multiple scenarios at once?

Yes. "We're thinking about a third kid AND my mom might need care" runs both scenarios sequentially and surfaces the cumulative load. See [[Worked Examples]].

---

## Accuracy

### How accurate are the projections?

Directional, not predictive. Five-year projections under any methodology are estimates. The skill is honest about this: every output is graded with 🟢 (anchored), 🟡 (industry estimate), 🔴 (illustrative).

### Where do the numbers come from?

Published sources: LendingTree, Yale Budget Lab, CareScout, Federal Reserve, BLS, NAR, Policygenius. Full source list in [`reference/data-sources.md`](https://github.com/rsatyan/can-we-afford-another/blob/main/reference/data-sources.md).

### What if the numbers are wrong for my region?

The skill defaults to national averages or mid-tier metro estimates. Daycare and eldercare costs vary 50-100% by state and metro. Treat the dollar figures as starting points and adjust for your actual region. The structural insights (the breaking-point pattern, the archetype, the levers) are more durable than the specific dollar amounts.

### What's not modeled?

- Investment returns and asset growth
- Tax optimization (federal, state, local)
- Estate planning (trusts, beneficiary designations)
- Insurance gap analysis
- Stock vesting, ESPP, deferred compensation
- Divorce, death, disability, business sale, inheritance, lawsuit

These all require a real financial plan with a CFP, CPA, and attorney. The skill is a first-pass stress test before that real plan happens.

---

## Geography and demographics

### I'm not in the US. Will this work?

The current version is calibrated for US 2026 data — USD, US healthcare/employment system, IRS/Medicare-based eldercare, US tariff exposure. The same architecture would work for other countries with different reference data, but that would be a fork, not a parameter change.

### I'm in [a specific US state with unusual rules]. Does the skill account for that?

Partially. The skill knows about state-level eldercare cost variation (CareScout data is state-level), unemployment caps, and parental leave laws. It does not deeply model state tax variations or state-specific Medicaid rules. Surface anything unusual about your state during the interview and the skill will flag it as worth checking with a state-specific professional.

### Single parents — does this work for me?

Yes. The skill's interview adapts. Single-income households change the math significantly, especially in the AI Layoff scenario (no spouse income to fall back on). Pre-positioning recommendations are stronger for single-income families.

### Same-sex couples — does this work?

Yes. The skill uses gender-neutral language by default and adapts to the names you give it. The financial math is the same.

### Blended families / step-kids — does this work?

The skill can handle blended families if the financial structure is shared (joint accounts, joint mortgage, both incomes pooled). If not — separate finances, child support flowing in or out — that's typically out of scope for a clean run.

---

## Technical

### Where do I install the skill?

[Claude skills documentation →](https://docs.claude.com/en/docs/claude-code/skills) for the official path. Most commonly, in your Claude Code or Claude Desktop skills folder.

### Can I deploy the simulator publicly?

Yes. The simulator is a single self-contained HTML file with no dependencies. Drop it on GitHub Pages, Netlify, Vercel, or any static host. The MIT license permits commercial use.

### Can I fork this and customize?

Yes. MIT-licensed. Fork it, calibrate to your country/region, change the archetypes, ship your version. The author asks only that meaningful improvements come back as PRs and that derivative work doesn't help people manipulate or harm others.

### Does the skill work in Claude.ai (web), Claude Code (CLI), or both?

Both. The skill definition (`SKILL.md`) is portable. The HTML deliverables (`Decision_Simulator.html`, `Archetype_Card.html`) work in any browser regardless of where the skill ran.

---

## Compliance

### Are you a registered investment advisor (RIA)?

No. The skill explicitly is not an RIA. Every output names this clearly.

### Are you a fiduciary?

No. The skill recommends users find a fee-only fiduciary at [napfa.org](https://www.napfa.org/find-an-advisor) for fiduciary advice.

### What if the skill gives me wrong advice?

The skill provides directional decision-support, not specific advice. If you act on the analysis without verifying with a qualified professional and something goes wrong, that's on you, not the skill. The disclaimers exist for a reason.

### Liability?

MIT license. No warranty. Use at your own risk.

---

## Author and project

### Who built this?

Satyan Avatara ([@rsatyan](https://github.com/rsatyan)) at [Avatara Consulting](https://avataragpt.com).

### Why?

Most "cost of raising a child" calculators on the internet give you a giant number with no context and no path forward. This skill exists to do the opposite — answer the question parents are actually asking ("can we afford this AND keep our credit AND keep our retirement on track?") with research-grounded analysis and specific levers.

### Can I contribute?

Yes. PRs welcome on:
- Additional scenarios (downsizing, career change, taking a sabbatical)
- Regional / international forks
- Better source-grading
- Improved archetype definitions
- Bug fixes and accessibility improvements

If you ship a meaningful improvement, a PR is welcome. If you ship a version that helps people manipulate or harm others, we're not friends.

---

## Next: [[Privacy and Disclaimers]]
